# Keywords Index: rtsp.c

**Source:** `third_party/curl/lib/rtsp.c`
**Total Keywords:** 500

---


## A

### `ANNOUNCE`

```
    break;
  case RTSPREQ_ANNOUNCE:
    p_request = "ANNOUNCE";
```

[↑ Back to docs](rtsp_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rtsp_c_docs.md)

### `AVP`

```
     subsequent data validity checks.*/
  /* e.g.: ' RTP/AVP/TCP;unicast;interleaved=5-6' */
  const char *start, *end;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Accept`

```

  /* Accept Headers for DESCRIBE requests */
  if(rtspreq == RTSPREQ_DESCRIBE) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `Agent`

```

  /* The User-Agent string might have been allocated in url.c already, because
     it might have been used in the proxy connect, but if we have got ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Allow`

```
     *
     * Allow any non whitespace content, up to the field separator or end of
     * line. RFC 2326 is not 100% clear on the session ID and for ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `absent`

```
        /* Respect section 4.4 of rfc2326: If the Content-Length header is
           absent, a length 0 must be assumed. */
        data->req.size = ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `accept`

```
  const char *p_session_id = NULL;
  const char *p_accept = NULL;
  const char *p_accept_encoding = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `accept_encoding`

```
  const char *p_accept = NULL;
  const char *p_accept_encoding = NULL;
  const char *p_range = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `actually`

```
      /* As stated in the http comments, it is probably not wise to
       * actually set a custom Content-Length in the headers */
      if(!Curl_che...
```

[↑ Back to docs](rtsp_c_docs.md)

### `agent`

```
  const char *p_transport = NULL;
  const char *p_uagent = NULL;
  const char *p_proxyuserpwd = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `ahead`

```
   *
   * Go ahead and use the Range stuff supplied for HTTP
   */
```

[↑ Back to docs](rtsp_c_docs.md)

### `all`

```

/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](rtsp_c_docs.md)

### `alloc`

```

  data->req.p.rtsp = rtsp = calloc(1, sizeof(struct RTSP));
  if(!rtsp)
```

[↑ Back to docs](rtsp_c_docs.md)

### `allocated`

```

  /* The User-Agent string might have been allocated in url.c already, because
     it might have been used in the proxy connect, but if we have got ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `allow`

```

  /* Setup the first_* fields to allow auth details get sent
     to this origin */
```

[↑ Back to docs](rtsp_c_docs.md)

### `already`

```

  /* Initialize the CSeq if not already done */
  if(data->state.rtsp_next_client_CSeq == 0)
```

[↑ Back to docs](rtsp_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `always`

```
/* this returns the socket to wait for in the DO and DOING state for the multi
   interface and then we are always _sending_ a request and thus we wai...
```

[↑ Back to docs](rtsp_c_docs.md)

### `amount`

```
 * @param buf      data read from connection
 * @param blen     amount of data in buf
 * @param is_eos   TRUE iff this is the last write
```

[↑ Back to docs](rtsp_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_c_docs.md)

### `any`

```
   * Free userpwd now --- cannot reuse this for Negotiate and possibly NTLM
   * with basic and digest, it will be freed anyway by the next request
  ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `anyway`

```
   * Free userpwd now --- cannot reuse this for Negotiate and possibly NTLM
   * with basic and digest, it will be freed anyway by the next request
  ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `application`

```
    p_accept = Curl_checkheaders(data, STRCONST("Accept"))?
      NULL:"Accept: application/sdp\r\n";

```

[↑ Back to docs](rtsp_c_docs.md)

### `applies`

```
   * Range Header
   * Only applies to PLAY, PAUSE, RECORD
   *
```

[↑ Back to docs](rtsp_c_docs.md)

### `aprintf`

```
      data->state.aptr.rtsp_transport =
        aprintf("Transport: %s\r\n",
                data->set.str[STRING_RTSP_TRANSPORT]);
```

[↑ Back to docs](rtsp_c_docs.md)

### `aptr`

```
    if(data->set.str[STRING_RTSP_TRANSPORT]) {
      Curl_safefree(data->state.aptr.rtsp_transport);

```

[↑ Back to docs](rtsp_c_docs.md)

### `arbitrary`

```

#define MAX_RTP_BUFFERSIZE 1000000 /* arbitrary */

```

[↑ Back to docs](rtsp_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_c_docs.md)

### `aspects`

```
/*
 * Function to check on various aspects of a connection.
 */
```

[↑ Back to docs](rtsp_c_docs.md)

### `assumed`

```
        /* Respect section 4.4 of rfc2326: If the Content-Length header is
           absent, a length 0 must be assumed. */
        data->req.size = ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `attach`

```
  rtsp_conncheck,                       /* connection_check */
  ZERO_NULL,                            /* attach connection */
  PORT_RTSP,           ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `auth`

```

  /* Setup the first_* fields to allow auth details get sent
     to this origin */
```

[↑ Back to docs](rtsp_c_docs.md)

### `authentication`

```

  /* setup the authentication headers */
  result = Curl_http_output_auth(data, conn, p_request, HTTPREQ_GET,
```

[↑ Back to docs](rtsp_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_c_docs.md)


## B

### `BODY`

```
/**
 * write any BODY bytes missing to the client, ignore the rest.
 */
```

[↑ Back to docs](rtsp_c_docs.md)

### `Bypass`

```

  /* Bypass HTTP empty-reply checks on receive */
  if(data->set.rtspreq == RTSPREQ_RECEIVE)
```

[↑ Back to docs](rtsp_c_docs.md)

### `basic`

```
   * Free userpwd now --- cannot reuse this for Negotiate and possibly NTLM
   * with basic and digest, it will be freed anyway by the next request
  ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rtsp_c_docs.md)

### `because`

```

  /* The User-Agent string might have been allocated in url.c already, because
     it might have been used in the proxy connect, but if we have got ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `become`

```
   interface and then we are always _sending_ a request and thus we wait for
   the single socket to become writable only */
static int rtsp_getsock_d...
```

[↑ Back to docs](rtsp_c_docs.md)

### `been`

```

  /* The User-Agent string might have been allocated in url.c already, because
     it might have been used in the proxy connect, but if we have got ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `blank`

```
    if(!*start) {
      failf(data, "Got a blank Session ID");
      return CURLE_RTSP_SESSION_ERROR;
```

[↑ Back to docs](rtsp_c_docs.md)

### `blen`

```
 * @param buf      data read from connection
 * @param blen     amount of data in buf
 * @param is_eos   TRUE iff this is the last write
```

[↑ Back to docs](rtsp_c_docs.md)

### `body`

```
   **/
  data->req.no_body = TRUE; /* most requests do not contain a body */
  switch(rtspreq) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `body_remain`

```
  struct rtsp_conn *rtspc = &(data->conn->proto.rtspc);
  curl_off_t body_remain;
  bool in_body;
```

[↑ Back to docs](rtsp_c_docs.md)

### `bool`

```
/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
static CURLcode ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `borked`

```
    data->req.done = FALSE;
  /* we SHOULD have consumed all bytes, unless the response is borked.
   * In which case we write out the left over bytes...
```

[↑ Back to docs](rtsp_c_docs.md)

### `break`

```
    p_request = "OPTIONS";
    break;
  case RTSPREQ_DESCRIBE:
```

[↑ Back to docs](rtsp_c_docs.md)

### `buf`

```
 * @param conn     the connection
 * @param buf      data read from connection
 * @param blen     amount of data in buf
```

[↑ Back to docs](rtsp_c_docs.md)

### `buffer`

```
  struct RTSP *rtsp = data->req.p.rtsp;
  struct dynbuf req_buffer;

```

[↑ Back to docs](rtsp_c_docs.md)

### `buffering`

```
        }
        /* junk/BODY, consume without buffering */
        *pconsumed += 1;
```

[↑ Back to docs](rtsp_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_c_docs.md)

### `byte`

```

  if(data->req.writebytecount) {
    /* if a request-body has been sent off, we make sure this progress is
```

[↑ Back to docs](rtsp_c_docs.md)

### `bytecount`

```

  if(data->req.writebytecount) {
    /* if a request-body has been sent off, we make sure this progress is
```

[↑ Back to docs](rtsp_c_docs.md)

### `bytes`

```
/**
 * write any BODY bytes missing to the client, ignore the rest.
 */
```

[↑ Back to docs](rtsp_c_docs.md)


## C

### `CLIENTWRITE_BODY`

```
      blen = (size_t)body_remain;
    return Curl_client_write(data, CLIENTWRITE_BODY, (char *)buf, blen);
  }
```

[↑ Back to docs](rtsp_c_docs.md)

### `CLIENTWRITE_EOS`

```
    result = Curl_client_write(data, CLIENTWRITE_BODY|
                               (is_eos? CLIENTWRITE_EOS:0),
                               (cha...
```

[↑ Back to docs](rtsp_c_docs.md)

### `CONNCHECK_ISDEAD`

```

  if(checks_to_perform & CONNCHECK_ISDEAD) {
    bool input_pending;
```

[↑ Back to docs](rtsp_c_docs.md)

### `CONNRESULT_DEAD`

```
    if(!Curl_conn_is_alive(data, conn, &input_pending))
      ret_val |= CONNRESULT_DEAD;
  }
```

[↑ Back to docs](rtsp_c_docs.md)

### `CONNRESULT_NONE`

```
{
  unsigned int ret_val = CONNRESULT_NONE;
  (void)data;
```

[↑ Back to docs](rtsp_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_c_docs.md)

### `CSeq`

```

  /* Initialize the CSeq if not already done */
  if(data->state.rtsp_next_client_CSeq == 0)
```

[↑ Back to docs](rtsp_c_docs.md)

### `CSeq_recv`

```
    long CSeq_sent = rtsp->CSeq_sent;
    long CSeq_recv = rtsp->CSeq_recv;
    if((data->set.rtspreq != RTSPREQ_RECEIVE) && (CSeq_sent != CSeq_recv))...
```

[↑ Back to docs](rtsp_c_docs.md)

### `CSeq_sent`

```
    /* Check the sequence numbers */
    long CSeq_sent = rtsp->CSeq_sent;
    long CSeq_recv = rtsp->CSeq_recv;
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```
    if(Curl_pgrsUpdate(data))
      result = CURLE_ABORTED_BY_CALLBACK;
  }
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    failf(data, "Got invalid RTSP request");
    return CURLE_BAD_FUNCTION_ARGUMENT;
  case RTSPREQ_OPTIONS:
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLE_OK`

```
  Curl_dyn_init(&conn->proto.rtspc.buf, MAX_RTP_BUFFERSIZE);
  return CURLE_OK;
}
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!rtsp)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLE_RECV_ERROR`

```
      DEBUGASSERT(0);
      return CURLE_RECV_ERROR;
    }
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLE_RTSP_CSEQ_ERROR`

```
            CSeq_sent, CSeq_recv);
      return CURLE_RTSP_CSEQ_ERROR;
    }
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLE_RTSP_SESSION_ERROR`

```
      failf(data, "Got a blank Session ID");
      return CURLE_RTSP_SESSION_ERROR;
    }
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLE_WRITE_ERROR`

```
    failf(data, "Cannot write a 0 size RTP packet.");
    return CURLE_WRITE_ERROR;
  }
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLOPT_INTERLEAVEDATA`

```
  /* If the user has configured CURLOPT_INTERLEAVEFUNCTION then use that
     function and any configured CURLOPT_INTERLEAVEDATA to write out the RTP
...
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLOPT_INTERLEAVEFUNCTION`

```

  /* If the user has configured CURLOPT_INTERLEAVEFUNCTION then use that
     function and any configured CURLOPT_INTERLEAVEDATA to write out the RTP
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLOPT_WRITEDATA`

```
     function and any configured CURLOPT_INTERLEAVEDATA to write out the RTP
     data. Otherwise, use the CURLOPT_WRITEFUNCTION with the CURLOPT_WRIT...
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLOPT_WRITEFUNCTION`

```
     function and any configured CURLOPT_INTERLEAVEDATA to write out the RTP
     data. Otherwise, use the CURLOPT_WRITEFUNCTION with the CURLOPT_WRIT...
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLPROTO_RTSP`

```
  PORT_RTSP,                            /* defport */
  CURLPROTO_RTSP,                       /* protocol */
  CURLPROTO_RTSP,                       /...
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY
  p_proxyuserpwd = data->state.aptr.proxyuserpwd;
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURL_DISABLE_RTSP`

```

#if !defined(CURL_DISABLE_RTSP) && !defined(USE_HYPER)

```

[↑ Back to docs](rtsp_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
          Curl_dyn_addf(&req_buffer,
                        "Content-Length: %" CURL_FORMAT_CURL_OFF_T"\r\n",
                        req_clen);
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURL_WRITEFUNC_PAUSE`

```

  if(CURL_WRITEFUNC_PAUSE == wrote) {
    failf(data, "Cannot pause RTP");
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURL_XFER_RECV`

```
  if(rtspreq == RTSPREQ_RECEIVE) {
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, TRUE);
    goto out;
```

[↑ Back to docs](rtsp_c_docs.md)

### `CURL_XFER_SENDRECV`

```

  Curl_xfer_setup1(data, CURL_XFER_SENDRECV, -1, TRUE);

```

[↑ Back to docs](rtsp_c_docs.md)

### `CURLcode`

```
/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
static CURLcode ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Cannot`

```
  if(len == 0) {
    failf(data, "Cannot write a 0 size RTP packet.");
    return CURLE_WRITE_ERROR;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Check`

```
  if(rtsp && !status && !httpStatus) {
    /* Check the sequence numbers */
    long CSeq_sent = rtsp->CSeq_sent;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Content`

```
      /* As stated in the http comments, it is probably not wise to
       * actually set a custom Content-Length in the headers */
      if(!Curl_che...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_RtspReq`

```
  CURLcode result = CURLE_OK;
  Curl_RtspReq rtspreq = data->set.rtspreq;
  struct RTSP *rtsp = data->req.p.rtsp;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_add_custom_headers`

```

  result = Curl_add_custom_headers(data, FALSE, &req_buffer);
  if(result)
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_add_timecondition`

```
  if((rtspreq == RTSPREQ_SETUP) || (rtspreq == RTSPREQ_DESCRIBE)) {
    result = Curl_add_timecondition(data, &req_buffer);
    if(result)
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_checkheaders`

```
  /* Transport Header for SETUP requests */
  p_transport = Curl_checkheaders(data, STRCONST("Transport"));
  if(rtspreq == RTSPREQ_SETUP && !p_transp...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_client_write`

```
      blen = (size_t)body_remain;
    return Curl_client_write(data, CLIENTWRITE_BODY, (char *)buf, blen);
  }
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_conn_is_alive`

```
    bool input_pending;
    if(!Curl_conn_is_alive(data, conn, &input_pending))
      ret_val |= CONNRESULT_DEAD;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_creader_set_buf`

```
        req_clen = (curl_off_t)plen;
        result = Curl_creader_set_buf(data, data->set.postfields, plen);
      }
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_creader_set_fread`

```
      data->state.httpreq = HTTPREQ_PUT;
      result = Curl_creader_set_fread(data, req_clen);
      if(result)
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_creader_set_null`

```
        req_clen = 0;
        result = Curl_creader_set_null(data);
      }
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_dyn_addf`

```
  result =
    Curl_dyn_addf(&req_buffer,
                  "%s %s RTSP/1.0\r\n" /* Request Stream-URI RTSP/1.0 */
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_dyn_addn`

```
        if(!Curl_checkheaders(data, STRCONST("Content-Type"))) {
          result = Curl_dyn_addn(&req_buffer,
                                 STRCON...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_dyn_free`

```
  (void) data;
  Curl_dyn_free(&conn->proto.rtspc.buf);
  return CURLE_OK;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_dyn_init`

```

  Curl_dyn_init(&conn->proto.rtspc.buf, MAX_RTP_BUFFERSIZE);
  return CURLE_OK;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_dyn_len`

```
    case RTP_PARSE_SKIP: {
      DEBUGASSERT(Curl_dyn_len(&rtspc->buf) == 0);
      while(blen && buf[0] != '$') {
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_dyn_ptr`

```
           * to write it directly as BODY data */
          result = rtp_write_body_junk(data, Curl_dyn_ptr(&rtspc->buf), 1);
          if(result)
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_easy`

```
/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
static CURLcode ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_handler`

```
 */
const struct Curl_handler Curl_handler_rtsp = {
  "rtsp",                               /* scheme */
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_handler_rtsp`

```
 */
const struct Curl_handler Curl_handler_rtsp = {
  "rtsp",                               /* scheme */
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_http_connect`

```

  httpStatus = Curl_http_connect(data, done);

```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_http_done`

```

  httpStatus = Curl_http_done(data, status, premature);

```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_http_output_auth`

```
  /* setup the authentication headers */
  result = Curl_http_output_auth(data, conn, p_request, HTTPREQ_GET,
                                 p_strea...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_http_write_resp_hds`

```
    rtspc->in_header = TRUE;
    result = Curl_http_write_resp_hds(data, buf, blen, &consumed);
    if(result)
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_memdup0`

```
      /* Copy the id substring into a new buffer */
      data->set.str[STRING_RTSP_SESSION_ID] = Curl_memdup0(start, idlen);
      if(!data->set.str[...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_pgrsSetUploadCounter`

```
       noted properly */
    Curl_pgrsSetUploadCounter(data, data->req.writebytecount);
    if(Curl_pgrsUpdate(data))
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_pgrsUpdate`

```
    Curl_pgrsSetUploadCounter(data, data->req.writebytecount);
    if(Curl_pgrsUpdate(data))
      result = CURLE_ABORTED_BY_CALLBACK;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_req_send`

```
  /* issue the request */
  result = Curl_req_send(data, &req_buffer);
  if(result) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_rtsp_parseheader`

```

CURLcode Curl_rtsp_parseheader(struct Curl_easy *data, const char *header)
{
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_safefree`

```
    if(data->set.str[STRING_RTSP_TRANSPORT]) {
      Curl_safefree(data->state.aptr.rtsp_transport);

```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_set_in_callback`

```

  Curl_set_in_callback(data, true);
  wrote = writeit((char *)ptr, 1, len, user_ptr);
```

[↑ Back to docs](rtsp_c_docs.md)

### `Curl_xfer_setup1`

```
  if(rtspreq == RTSPREQ_RECEIVE) {
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, TRUE);
    goto out;
```

[↑ Back to docs](rtsp_c_docs.md)

### `call`

```

/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](rtsp_c_docs.md)

### `called`

```

/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](rtsp_c_docs.md)

### `calloc`

```

  data->req.p.rtsp = rtsp = calloc(1, sizeof(struct RTSP));
  if(!rtsp)
```

[↑ Back to docs](rtsp_c_docs.md)

### `cannot`

```
  if(Curl_checkheaders(data, STRCONST("CSeq"))) {
    failf(data, "CSeq cannot be set as a custom header.");
    result = CURLE_RTSP_CSEQ_ERROR;
```

[↑ Back to docs](rtsp_c_docs.md)

### `case`

```
#include "rtsp.h"
#include "strcase.h"
#include "select.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `cfilters`

```
#include "connect.h"
#include "cfilters.h"
#include "strdup.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `chan`

```

  data->conn->proto.rtspc.rtp_channel = -1;

```

[↑ Back to docs](rtsp_c_docs.md)

### `chan1`

```
    if(checkprefix("interleaved=", start)) {
      long chan1, chan2, chan;
      char *endp;
```

[↑ Back to docs](rtsp_c_docs.md)

### `chan2`

```
    if(checkprefix("interleaved=", start)) {
      long chan1, chan2, chan;
      char *endp;
```

[↑ Back to docs](rtsp_c_docs.md)

### `channel`

```

  data->conn->proto.rtspc.rtp_channel = -1;

```

[↑ Back to docs](rtsp_c_docs.md)

### `channels`

```
  /* If we receive multiple Transport response-headers, the linterleaved
     channels of each response header is recorded and used together for
     ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `char`

```

#define RTP_PKT_LENGTH(p) ((((unsigned int)((unsigned char)((p)[2]))) << 8) | \
                            ((unsigned int)((unsigned char)((p)[3])))...
```

[↑ Back to docs](rtsp_c_docs.md)

### `check`

```
                                      struct connectdata *conn);
static unsigned int rtsp_conncheck(struct Curl_easy *data,
                          ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `checkprefix`

```
{
  if(checkprefix("CSeq:", header)) {
    long CSeq = 0;
```

[↑ Back to docs](rtsp_c_docs.md)

### `checks`

```
                                   struct connectdata *check,
                                   unsigned int checks_to_perform);

```

[↑ Back to docs](rtsp_c_docs.md)

### `checks_to_perform`

```
                                   struct connectdata *check,
                                   unsigned int checks_to_perform);

```

[↑ Back to docs](rtsp_c_docs.md)

### `chunk`

```
     (rtspc->state == RTP_PARSE_SKIP)) {
    /* In special mode RECEIVE, we just process one chunk of network
     * data, so we stop the transfer her...
```

[↑ Back to docs](rtsp_c_docs.md)

### `clear`

```
     * Allow any non whitespace content, up to the field separator or end of
     * line. RFC 2326 is not 100% clear on the session ID and for example...
```

[↑ Back to docs](rtsp_c_docs.md)

### `client`

```
static
CURLcode rtp_client_write(struct Curl_easy *data, const char *ptr, size_t len);
static
```

[↑ Back to docs](rtsp_c_docs.md)

### `comments`

```
    if(req_clen > 0) {
      /* As stated in the http comments, it is probably not wise to
       * actually set a custom Content-Length in the header...
```

[↑ Back to docs](rtsp_c_docs.md)

### `compare`

```

      /* If the Session ID is set, then compare */
      if(strlen(data->set.str[STRING_RTSP_SESSION_ID]) != idlen ||
```

[↑ Back to docs](rtsp_c_docs.md)

### `comparison`

```
   * Rather than do a normal alloc line, keep the session_id unformatted
   * to make comparison easier
   */
```

[↑ Back to docs](rtsp_c_docs.md)

### `complete`

```
 * @param is_eos   TRUE iff this is the last write
 * @param readmore out, TRUE iff complete buf was consumed and more data
 *                 is need...
```

[↑ Back to docs](rtsp_c_docs.md)

### `configured`

```

  /* If the user has configured CURLOPT_INTERLEAVEFUNCTION then use that
     function and any configured CURLOPT_INTERLEAVEDATA to write out the RTP
```

[↑ Back to docs](rtsp_c_docs.md)

### `conn`

```
#include "select.h"
#include "connect.h"
#include "cfilters.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `connect`

```
#include "select.h"
#include "connect.h"
#include "cfilters.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `connect_it`

```
  ZERO_NULL,                            /* do_more */
  rtsp_connect,                         /* connect_it */
  ZERO_NULL,                           ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `connectdata`

```
static CURLcode rtsp_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead);
static int rtsp_getsock_...
```

[↑ Back to docs](rtsp_c_docs.md)

### `connecting`

```
  rtsp_connect,                         /* connect_it */
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                        ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `connection`

```
 * @param data     the transfer
 * @param conn     the connection
 * @param buf      data read from connection
```

[↑ Back to docs](rtsp_c_docs.md)

### `connection_check`

```
  ZERO_NULL,                            /* write_resp_hd */
  rtsp_conncheck,                       /* connection_check */
  ZERO_NULL,               ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `const`

```
static CURLcode rtsp_rtp_write_resp(struct Curl_easy *data,
                                    const char *buf,
                                    s...
```

[↑ Back to docs](rtsp_c_docs.md)

### `consume`

```
 * @param is_eos   TRUE iff this is the last write
 * @param readmore out, TRUE iff complete buf was consumed and more data
 *                 is need...
```

[↑ Back to docs](rtsp_c_docs.md)

### `consumed`

```
 * @param is_eos   TRUE iff this is the last write
 * @param readmore out, TRUE iff complete buf was consumed and more data
 *                 is need...
```

[↑ Back to docs](rtsp_c_docs.md)

### `contain`

```
   **/
  data->req.no_body = TRUE; /* most requests do not contain a body */
  switch(rtspreq) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `content`

```
     rtspreq == RTSPREQ_GET_PARAMETER) {
    curl_off_t req_clen; /* request content length */

```

[↑ Back to docs](rtsp_c_docs.md)

### `continue`

```
        else {
          /* count the '$' as skip and continue */
          skip_len = 1;
```

[↑ Back to docs](rtsp_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rtsp_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `could`

```
          if(strncmp(buf, "RTSP/", (blen < 5) ? blen : 5) == 0) {
            /* This could be the next response, no consume and return */
           ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `count`

```

  if(data->req.writebytecount) {
    /* if a request-body has been sent off, we make sure this progress is
```

[↑ Back to docs](rtsp_c_docs.md)

### `covered`

```
     * line. RFC 2326 is not 100% clear on the session ID and for example
     * gstreamer does url-encoded session ID's not covered by the standard.
...
```

[↑ Back to docs](rtsp_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `curl_off_t`

```
     rtspreq == RTSPREQ_GET_PARAMETER) {
    curl_off_t req_clen; /* request content length */

```

[↑ Back to docs](rtsp_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](rtsp_c_docs.md)

### `curl_socket_t`

```
static int rtsp_getsock_do(struct Curl_easy *data,
                           struct connectdata *conn, curl_socket_t *socks);

```

[↑ Back to docs](rtsp_c_docs.md)

### `curl_write_callback`

```
  size_t wrote;
  curl_write_callback writeit;
  void *user_ptr;
```

[↑ Back to docs](rtsp_c_docs.md)

### `custom`

```
   * Since all RTSP requests are included here, there is no need to
   * support custom requests like HTTP.
   **/
```

[↑ Back to docs](rtsp_c_docs.md)


## D

### `DEBUGASSERT`

```
  body_remain = in_body? (data->req.size - data->req.bytecount) : 0;
  DEBUGASSERT(body_remain >= 0);
  if(body_remain) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `DEBUGF`

```
            if(*pconsumed) {
              DEBUGF(infof(data, "RTP rtsp_filter_rtp[SKIP] RTSP/ prefix, "
                           "skipping %zd byte...
```

[↑ Back to docs](rtsp_c_docs.md)

### `DESCRIBE`

```
    break;
  case RTSPREQ_DESCRIBE:
    p_request = "DESCRIBE";
```

[↑ Back to docs](rtsp_c_docs.md)

### `DOING`

```

/* this returns the socket to wait for in the DO and DOING state for the multi
   interface and then we are always _sending_ a request and thus we wa...
```

[↑ Back to docs](rtsp_c_docs.md)

### `DYN_RTSP_REQ_HEADER`

```
  /* Initialize a dynamic send buffer */
  Curl_dyn_init(&req_buffer, DYN_RTSP_REQ_HEADER);

```

[↑ Back to docs](rtsp_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `Default`

```

  /* Stream URI. Default to server '*' if not specified */
  if(data->set.str[STRING_RTSP_STREAM_URI]) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `data`

```

#include "urldata.h"
#include <curl/curl.h>
```

[↑ Back to docs](rtsp_c_docs.md)

### `dead`

```
static CURLcode rtsp_disconnect(struct Curl_easy *data,
                                struct connectdata *conn, bool dead);
static int rtsp_getsock_...
```

[↑ Back to docs](rtsp_c_docs.md)

### `deal`

```
   * In which case we write out the left over bytes, letting the client
   * writer deal with it (it will report EXCESS and fail the transfer). */
  D...
```

[↑ Back to docs](rtsp_c_docs.md)

### `default`

```
  switch(rtspreq) {
  default:
    failf(data, "Got invalid RTSP request");
```

[↑ Back to docs](rtsp_c_docs.md)

### `define`

```

#if !defined(CURL_DISABLE_RTSP) && !defined(USE_HYPER)

```

[↑ Back to docs](rtsp_c_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_RTSP) && !defined(USE_HYPER)

```

[↑ Back to docs](rtsp_c_docs.md)

### `defport`

```
  ZERO_NULL,                            /* attach connection */
  PORT_RTSP,                            /* defport */
  CURLPROTO_RTSP,               ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_c_docs.md)

### `details`

```

  /* Setup the first_* fields to allow auth details get sent
     to this origin */
```

[↑ Back to docs](rtsp_c_docs.md)

### `determined`

```
  case RTSPREQ_GET_PARAMETER:
    /* GET_PARAMETER's no_body status is determined later */
    p_request = "GET_PARAMETER";
```

[↑ Back to docs](rtsp_c_docs.md)

### `did`

```
      failf(data,
            "The CSeq of this request %ld did not match the response %ld",
            CSeq_sent, CSeq_recv);
```

[↑ Back to docs](rtsp_c_docs.md)

### `digest`

```
   * Free userpwd now --- cannot reuse this for Negotiate and possibly NTLM
   * with basic and digest, it will be freed anyway by the next request
  ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `directly`

```
           * it from an earlier call. We cannot un-consume it and have
           * to write it directly as BODY data */
          result = rtp_write_...
```

[↑ Back to docs](rtsp_c_docs.md)

### `disconnect`

```
static CURLcode rtsp_connect(struct Curl_easy *data, bool *done);
static CURLcode rtsp_disconnect(struct Curl_easy *data,
                            ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rtsp_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_c_docs.md)

### `do_it`

```
  rtsp_setup_connection,                /* setup_connection */
  rtsp_do,                              /* do_it */
  rtsp_done,                       ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `do_more`

```
  rtsp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  rtsp_connect,                         /* co...
```

[↑ Back to docs](rtsp_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `does`

```
     * line. RFC 2326 is not 100% clear on the session ID and for example
     * gstreamer does url-encoded session ID's not covered by the standard.
...
```

[↑ Back to docs](rtsp_c_docs.md)

### `doing`

```
  ZERO_NULL,                            /* connecting */
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /...
```

[↑ Back to docs](rtsp_c_docs.md)

### `doing_getsock`

```
  ZERO_NULL,                            /* proto_getsock */
  rtsp_getsock_do,                      /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `domore_getsock`

```
  rtsp_getsock_do,                      /* doing_getsock */
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                 ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `done`

```
/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
static CURLcode ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `download_done`

```
        data->req.size = 0;
        data->req.download_done = TRUE;
      }
```

[↑ Back to docs](rtsp_c_docs.md)

### `dynamic`

```
  *done = TRUE;
  /* Initialize a dynamic send buffer */
  Curl_dyn_init(&req_buffer, DYN_RTSP_REQ_HEADER);
```

[↑ Back to docs](rtsp_c_docs.md)

### `dynbuf`

```
  struct RTSP *rtsp = data->req.p.rtsp;
  struct dynbuf req_buffer;

```

[↑ Back to docs](rtsp_c_docs.md)


## E

### `EXCESS`

```
   * In which case we write out the left over bytes, letting the client
   * writer deal with it (it will report EXCESS and fail the transfer). */
  D...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Encoding`

```

    /* Accept-Encoding header */
    if(!Curl_checkheaders(data, STRCONST("Accept-Encoding")) &&
```

[↑ Back to docs](rtsp_c_docs.md)

### `each`

```
  /* If we receive multiple Transport response-headers, the linterleaved
     channels of each response header is recorded and used together for
     ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `earlier`

```
          /* We did not consume the initial '$' in our buffer, but had
           * it from an earlier call. We cannot un-consume it and have
        ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `easier`

```
   * Rather than do a normal alloc line, keep the session_id unformatted
   * to make comparison easier
   */
```

[↑ Back to docs](rtsp_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `else`

```
  }
  else {
    p_stream_uri = "*";
```

[↑ Back to docs](rtsp_c_docs.md)

### `empty`

```

  /* Bypass HTTP empty-reply checks on receive */
  if(data->set.rtspreq == RTSPREQ_RECEIVE)
```

[↑ Back to docs](rtsp_c_docs.md)

### `encoded`

```
     * line. RFC 2326 is not 100% clear on the session ID and for example
     * gstreamer does url-encoded session ID's not covered by the standard.
...
```

[↑ Back to docs](rtsp_c_docs.md)

### `encoding`

```
  const char *p_accept = NULL;
  const char *p_accept_encoding = NULL;
  const char *p_range = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `end`

```
#include "transfer.h"
#include "sendf.h"
#include "multiif.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `endif`

```
  p_proxyuserpwd = data->state.aptr.proxyuserpwd;
#endif
  p_userpwd = data->state.aptr.userpwd;
```

[↑ Back to docs](rtsp_c_docs.md)

### `endp`

```
    long CSeq = 0;
    char *endp;
    const char *p = &header[5];
```

[↑ Back to docs](rtsp_c_docs.md)

### `engine`

```

/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](rtsp_c_docs.md)

### `eos`

```
 * @param blen     amount of data in buf
 * @param is_eos   TRUE iff this is the last write
 * @param readmore out, TRUE iff complete buf was consumed...
```

[↑ Back to docs](rtsp_c_docs.md)

### `erase`

```
     it might have been used in the proxy connect, but if we have got a header
     with the user-agent string specified, we erase the previously made...
```

[↑ Back to docs](rtsp_c_docs.md)

### `example`

```
     * Allow any non whitespace content, up to the field separator or end of
     * line. RFC 2326 is not 100% clear on the session ID and for example...
```

[↑ Back to docs](rtsp_c_docs.md)

### `excess`

```
    if(blen && !data->req.header)
      DEBUGF(infof(data, "RTSP: %zu bytes, possibly excess in response body",
                   blen));
```

[↑ Back to docs](rtsp_c_docs.md)

### `expect`

```
      }
      /* a valid channel, so we expect this to be a real RTP message */
      rtspc->rtp_channel = (unsigned char)buf[0];
```

[↑ Back to docs](rtsp_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `extract`

```

  /* If header parsing is not ongoing, extract RTP messages */
  if(!rtspc->in_header) {
```

[↑ Back to docs](rtsp_c_docs.md)


## F

### `FALSE`

```
    p_request = "DESCRIBE";
    data->req.no_body = FALSE;
    break;
```

[↑ Back to docs](rtsp_c_docs.md)

### `FIRSTSOCKET`

```
  (void)data;
  socks[0] = conn->sock[FIRSTSOCKET];
  return GETSOCK_WRITESOCK(0);
```

[↑ Back to docs](rtsp_c_docs.md)

### `Failed`

```
  if(result) {
    failf(data, "Failed sending RTSP request");
    goto out;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Find`

```

    /* Find the first non-space letter */
    start = header + 8;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Finish`

```

  /* Finish the request buffer */
  result = Curl_dyn_addn(&req_buffer, STRCONST("\r\n"));
```

[↑ Back to docs](rtsp_c_docs.md)

### `Free`

```
  /*
   * Free userpwd now --- cannot reuse this for Negotiate and possibly NTLM
   * with basic and digest, it will be freed anyway by the next reque...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Function`

```
/*
 * Function to check on various aspects of a connection.
 */
```

[↑ Back to docs](rtsp_c_docs.md)

### `fail`

```
    if((data->set.rtspreq != RTSPREQ_RECEIVE) && (CSeq_sent != CSeq_recv)) {
      failf(data,
            "The CSeq of this request %ld did not match...
```

[↑ Back to docs](rtsp_c_docs.md)

### `failf`

```
    if((data->set.rtspreq != RTSPREQ_RECEIVE) && (CSeq_sent != CSeq_recv)) {
      failf(data,
            "The CSeq of this request %ld did not match...
```

[↑ Back to docs](rtsp_c_docs.md)

### `false`

```
  wrote = writeit((char *)ptr, 1, len, user_ptr);
  Curl_set_in_callback(data, false);

```

[↑ Back to docs](rtsp_c_docs.md)

### `family`

```
  CURLPROTO_RTSP,                       /* protocol */
  CURLPROTO_RTSP,                       /* family */
  PROTOPT_NONE                          /*...
```

[↑ Back to docs](rtsp_c_docs.md)

### `field`

```

  /* Setup the first_* fields to allow auth details get sent
     to this origin */
```

[↑ Back to docs](rtsp_c_docs.md)

### `fields`

```

  /* Setup the first_* fields to allow auth details get sent
     to this origin */
```

[↑ Back to docs](rtsp_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_c_docs.md)

### `files`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `find`

```
    else {
      /* If the Session ID is not set, and we find it in a response, then set
       * it.
```

[↑ Back to docs](rtsp_c_docs.md)

### `first`

```

  /* Setup the first_* fields to allow auth details get sent
     to this origin */
```

[↑ Back to docs](rtsp_c_docs.md)

### `first_`

```

  /* Setup the first_* fields to allow auth details get sent
     to this origin */
```

[↑ Back to docs](rtsp_c_docs.md)

### `first_host`

```

  if(!data->state.first_host) {
    data->state.first_host = strdup(conn->host.name);
```

[↑ Back to docs](rtsp_c_docs.md)

### `first_remote_port`

```

    data->state.first_remote_port = conn->remote_port;
    data->state.first_remote_protocol = conn->handler->protocol;
```

[↑ Back to docs](rtsp_c_docs.md)

### `first_remote_protocol`

```
    data->state.first_remote_port = conn->remote_port;
    data->state.first_remote_protocol = conn->handler->protocol;
  }
```

[↑ Back to docs](rtsp_c_docs.md)

### `flags`

```
  CURLPROTO_RTSP,                       /* family */
  PROTOPT_NONE                          /* flags */
};
```

[↑ Back to docs](rtsp_c_docs.md)

### `flush`

```
        if(skip_len) {
          /* end of junk/BODY bytes, flush */
          result = rtp_write_body_junk(data,
```

[↑ Back to docs](rtsp_c_docs.md)

### `for`

```
                                   struct connectdata *check,
                                   unsigned int checks_to_perform);

```

[↑ Back to docs](rtsp_c_docs.md)

### `freed`

```
   * Free userpwd now --- cannot reuse this for Negotiate and possibly NTLM
   * with basic and digest, it will be freed anyway by the next request
  ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `from`

```
 * @param conn     the connection
 * @param buf      data read from connection
 * @param blen     amount of data in buf
```

[↑ Back to docs](rtsp_c_docs.md)

### `function`

```

/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](rtsp_c_docs.md)

### `functions`

```

/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](rtsp_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `fwrite_func`

```
  else {
    writeit = data->set.fwrite_func;
    user_ptr = data->set.out;
```

[↑ Back to docs](rtsp_c_docs.md)

### `fwrite_rtp`

```
     pointer to write out the RTP data. */
  if(data->set.fwrite_rtp) {
    writeit = data->set.fwrite_rtp;
```

[↑ Back to docs](rtsp_c_docs.md)


## G

### `GETSOCK_WRITESOCK`

```
  socks[0] = conn->sock[FIRSTSOCKET];
  return GETSOCK_WRITESOCK(0);
}
```

[↑ Back to docs](rtsp_c_docs.md)

### `GET_PARAMETER`

```
    break;
  case RTSPREQ_GET_PARAMETER:
    /* GET_PARAMETER's no_body status is determined later */
```

[↑ Back to docs](rtsp_c_docs.md)

### `Got`

```
       (data->conn->proto.rtspc.rtp_channel == -1)) {
      infof(data, "Got an RTP Receive with a CSeq of %ld", CSeq_recv);
    }
```

[↑ Back to docs](rtsp_c_docs.md)

### `get`

```
                                struct connectdata *conn, bool dead);
static int rtsp_getsock_do(struct Curl_easy *data,
                           st...
```

[↑ Back to docs](rtsp_c_docs.md)

### `got`

```
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, TRUE);
    goto out;
  }
```

[↑ Back to docs](rtsp_c_docs.md)

### `goto`

```
    Curl_xfer_setup1(data, CURL_XFER_RECV, -1, TRUE);
    goto out;
  }
```

[↑ Back to docs](rtsp_c_docs.md)

### `gstreamer`

```
     * line. RFC 2326 is not 100% clear on the session ID and for example
     * gstreamer does url-encoded session ID's not covered by the standard.
...
```

[↑ Back to docs](rtsp_c_docs.md)


## H

### `HTTP`

```

  /* Bypass HTTP empty-reply checks on receive */
  if(data->set.rtspreq == RTSPREQ_RECEIVE)
```

[↑ Back to docs](rtsp_c_docs.md)

### `HTTPREQ_GET`

```
  /* setup the authentication headers */
  result = Curl_http_output_auth(data, conn, p_request, HTTPREQ_GET,
                                 p_strea...
```

[↑ Back to docs](rtsp_c_docs.md)

### `HTTPREQ_HEAD`

```
      /* Check for an empty GET_PARAMETER (heartbeat) request */
      data->state.httpreq = HTTPREQ_HEAD;
      data->req.no_body = TRUE;
```

[↑ Back to docs](rtsp_c_docs.md)

### `HTTPREQ_PUT`

```
      req_clen = data->state.infilesize;
      data->state.httpreq = HTTPREQ_PUT;
      result = Curl_creader_set_fread(data, req_clen);
```

[↑ Back to docs](rtsp_c_docs.md)

### `Header`

```

  /* Transport Header for SETUP requests */
  p_transport = Curl_checkheaders(data, STRCONST("Transport"));
```

[↑ Back to docs](rtsp_c_docs.md)

### `Headers`

```

  /* Accept Headers for DESCRIBE requests */
  if(rtspreq == RTSPREQ_DESCRIBE) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `Hyper`

```

#endif /* CURL_DISABLE_RTSP or using Hyper */

```

[↑ Back to docs](rtsp_c_docs.md)

### `had`

```
        if(*pconsumed == 0) {
          /* We did not consume the initial '$' in our buffer, but had
           * it from an earlier call. We cannot u...
```

[↑ Back to docs](rtsp_c_docs.md)

### `handle`

```
/*
 * RTSP handler interface.
 */
```

[↑ Back to docs](rtsp_c_docs.md)

### `handler`

```
/*
 * RTSP handler interface.
 */
```

[↑ Back to docs](rtsp_c_docs.md)

### `has`

```
  if(data->req.writebytecount) {
    /* if a request-body has been sent off, we make sure this progress is
       noted properly */
```

[↑ Back to docs](rtsp_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `header`

```
  /* Transport Header for SETUP requests */
  p_transport = Curl_checkheaders(data, STRCONST("Transport"));
  if(rtspreq == RTSPREQ_SETUP && !p_transp...
```

[↑ Back to docs](rtsp_c_docs.md)

### `headerline`

```

  in_body = (data->req.headerline && !rtspc->in_header) &&
            (data->req.size >= 0) &&
```

[↑ Back to docs](rtsp_c_docs.md)

### `headers`

```
  /* Transport Header for SETUP requests */
  p_transport = Curl_checkheaders(data, STRCONST("Transport"));
  if(rtspreq == RTSPREQ_SETUP && !p_transp...
```

[↑ Back to docs](rtsp_c_docs.md)

### `heartbeat`

```
    else if(rtspreq == RTSPREQ_GET_PARAMETER) {
      /* Check for an empty GET_PARAMETER (heartbeat) request */
      data->state.httpreq = HTTPREQ_H...
```

[↑ Back to docs](rtsp_c_docs.md)

### `here`

```
  /* Setup the 'p_request' pointer to the proper p_request string
   * Since all RTSP requests are included here, there is no need to
   * support cus...
```

[↑ Back to docs](rtsp_c_docs.md)

### `host`

```

  if(!data->state.first_host) {
    data->state.first_host = strdup(conn->host.name);
```

[↑ Back to docs](rtsp_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `httpreq`

```
      req_clen = data->state.infilesize;
      data->state.httpreq = HTTPREQ_PUT;
      result = Curl_creader_set_fread(data, req_clen);
```

[↑ Back to docs](rtsp_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](rtsp_c_docs.md)


## I

### `ISBLANK`

```
    const char *p = &header[5];
    while(ISBLANK(*p))
      p++;
```

[↑ Back to docs](rtsp_c_docs.md)

### `ISSPACE`

```
    end = start;
    while(*end && *end != ';' && !ISSPACE(*end))
      end++;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `Increment`

```

  /* Increment the CSeq on success */
  data->state.rtsp_next_client_CSeq++;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Initialize`

```

  /* Initialize the CSeq if not already done */
  if(data->state.rtsp_next_client_CSeq == 0)
```

[↑ Back to docs](rtsp_c_docs.md)

### `idlen`

```
    const char *start, *end;
    size_t idlen;

```

[↑ Back to docs](rtsp_c_docs.md)

### `idx`

```
    case RTP_PARSE_CHANNEL: {
      int idx = ((unsigned char)buf[0]) / 8;
      int off = ((unsigned char)buf[0]) % 8;
```

[↑ Back to docs](rtsp_c_docs.md)

### `iff`

```
 * @param blen     amount of data in buf
 * @param is_eos   TRUE iff this is the last write
 * @param readmore out, TRUE iff complete buf was consumed...
```

[↑ Back to docs](rtsp_c_docs.md)

### `ifndef`

```

#ifndef CURL_DISABLE_PROXY
  p_proxyuserpwd = data->state.aptr.proxyuserpwd;
```

[↑ Back to docs](rtsp_c_docs.md)

### `ignore`

```
/**
 * write any BODY bytes missing to the client, ignore the rest.
 */
```

[↑ Back to docs](rtsp_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `in_body`

```
  curl_off_t body_remain;
  bool in_body;

```

[↑ Back to docs](rtsp_c_docs.md)

### `in_header`

```

  in_body = (data->req.headerline && !rtspc->in_header) &&
            (data->req.size >= 0) &&
```

[↑ Back to docs](rtsp_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](rtsp_c_docs.md)

### `included`

```
  /* Setup the 'p_request' pointer to the proper p_request string
   * Since all RTSP requests are included here, there is no need to
   * support cus...
```

[↑ Back to docs](rtsp_c_docs.md)

### `incomplete`

```
    /* In special mode RECEIVE, we just process one chunk of network
     * data, so we stop the transfer here, if we have no incomplete
     * RTP me...
```

[↑ Back to docs](rtsp_c_docs.md)

### `infilesize`

```
    if(data->state.upload) {
      req_clen = data->state.infilesize;
      data->state.httpreq = HTTPREQ_PUT;
```

[↑ Back to docs](rtsp_c_docs.md)

### `infof`

```
       (data->conn->proto.rtspc.rtp_channel == -1)) {
      infof(data, "Got an RTP Receive with a CSeq of %ld", CSeq_recv);
    }
```

[↑ Back to docs](rtsp_c_docs.md)

### `initial`

```
        if(*pconsumed == 0) {
          /* We did not consume the initial '$' in our buffer, but had
           * it from an earlier call. We cannot u...
```

[↑ Back to docs](rtsp_c_docs.md)

### `input_pending`

```
  if(checks_to_perform & CONNCHECK_ISDEAD) {
    bool input_pending;
    if(!Curl_conn_is_alive(data, conn, &input_pending))
```

[↑ Back to docs](rtsp_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `interface`

```
/* this returns the socket to wait for in the DO and DOING state for the multi
   interface and then we are always _sending_ a request and thus we wai...
```

[↑ Back to docs](rtsp_c_docs.md)

### `interleaved`

```
    p_request = "";
    /* Treat interleaved RTP as body */
    data->req.no_body = FALSE;
```

[↑ Back to docs](rtsp_c_docs.md)

### `into`

```

      /* Copy the id substring into a new buffer */
      data->set.str[STRING_RTSP_SESSION_ID] = Curl_memdup0(start, idlen);
```

[↑ Back to docs](rtsp_c_docs.md)

### `invalid`

```
  default:
    failf(data, "Got invalid RTSP request");
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](rtsp_c_docs.md)

### `is_eos`

```
 * @param blen     amount of data in buf
 * @param is_eos   TRUE iff this is the last write
 * @param readmore out, TRUE iff complete buf was consumed...
```

[↑ Back to docs](rtsp_c_docs.md)

### `issue`

```
                                RTSPREQ_SETUP))) {
    failf(data, "Refusing to issue an RTSP request [%s] without a session ID.",
          p_request...
```

[↑ Back to docs](rtsp_c_docs.md)


## J

### `junk`

```
 */
static CURLcode rtp_write_body_junk(struct Curl_easy *data,
                                    const char *buf,
```

[↑ Back to docs](rtsp_c_docs.md)

### `just`

```
     (rtspc->state == RTP_PARSE_SKIP)) {
    /* In special mode RECEIVE, we just process one chunk of network
     * data, so we stop the transfer her...
```

[↑ Back to docs](rtsp_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `keep`

```
  /*
   * Rather than do a normal alloc line, keep the session_id unformatted
   * to make comparison easier
```

[↑ Back to docs](rtsp_c_docs.md)


## L

### `Length`

```
      /* As stated in the http comments, it is probably not wise to
       * actually set a custom Content-Length in the headers */
      if(!Curl_che...
```

[↑ Back to docs](rtsp_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `Line`

```
         strncmp(start, data->set.str[STRING_RTSP_SESSION_ID], idlen)) {
        failf(data, "Got RTSP Session ID Line [%s], but wanted ID [%s]",
    ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `last`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `later`

```
  case RTSPREQ_GET_PARAMETER:
    /* GET_PARAMETER's no_body status is determined later */
    p_request = "GET_PARAMETER";
```

[↑ Back to docs](rtsp_c_docs.md)

### `left`

```
  /* we SHOULD have consumed all bytes, unless the response is borked.
   * In which case we write out the left over bytes, letting the client
   * wr...
```

[↑ Back to docs](rtsp_c_docs.md)

### `len`

```
 * @param buf      data read from connection
 * @param blen     amount of data in buf
 * @param is_eos   TRUE iff this is the last write
```

[↑ Back to docs](rtsp_c_docs.md)

### `length`

```
     rtspreq == RTSPREQ_GET_PARAMETER) {
    curl_off_t req_clen; /* request content length */

```

[↑ Back to docs](rtsp_c_docs.md)

### `letter`

```

    /* Find the first non-space letter */
    start = header + 8;
```

[↑ Back to docs](rtsp_c_docs.md)

### `letting`

```
  /* we SHOULD have consumed all bytes, unless the response is borked.
   * In which case we write out the left over bytes, letting the client
   * wr...
```

[↑ Back to docs](rtsp_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_c_docs.md)

### `like`

```
   * Since all RTSP requests are included here, there is no need to
   * support custom requests like HTTP.
   **/
```

[↑ Back to docs](rtsp_c_docs.md)

### `line`

```
    if(!Curl_checkheaders(data, STRCONST("Range")) && data->state.range) {
      Curl_safefree(data->state.aptr.rangeline);
      data->state.aptr.ran...
```

[↑ Back to docs](rtsp_c_docs.md)

### `linterleaved`

```
{
  /* If we receive multiple Transport response-headers, the linterleaved
     channels of each response header is recorded and used together for
```

[↑ Back to docs](rtsp_c_docs.md)

### `long`

```
    /* Check the sequence numbers */
    long CSeq_sent = rtsp->CSeq_sent;
    long CSeq_recv = rtsp->CSeq_recv;
```

[↑ Back to docs](rtsp_c_docs.md)


## M

### `MAX_RTP_BUFFERSIZE`

```

#define MAX_RTP_BUFFERSIZE 1000000 /* arbitrary */

```

[↑ Back to docs](rtsp_c_docs.md)

### `made`

```
     it might have been used in the proxy connect, but if we have got a header
     with the user-agent string specified, we erase the previously made...
```

[↑ Back to docs](rtsp_c_docs.md)

### `main`

```

/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](rtsp_c_docs.md)

### `make`

```
   * Rather than do a normal alloc line, keep the session_id unformatted
   * to make comparison easier
   */
```

[↑ Back to docs](rtsp_c_docs.md)

### `mark`

```
      struct RTSP *rtsp = data->req.p.rtsp;
      rtsp->CSeq_recv = CSeq; /* mark the request */
      data->state.rtsp_CSeq_recv = CSeq; /* update th...
```

[↑ Back to docs](rtsp_c_docs.md)

### `match`

```
      failf(data,
            "The CSeq of this request %ld did not match the response %ld",
            CSeq_sent, CSeq_recv);
```

[↑ Back to docs](rtsp_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](rtsp_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_c_docs.md)

### `message`

```
      if(blen && buf[0] == '$') {
        /* possible start of an RTP message, buffer */
        if(skip_len) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `messages`

```

  /* If header parsing is not ongoing, extract RTP messages */
  if(!rtspc->in_header) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `might`

```

  /* The User-Agent string might have been allocated in url.c already, because
     it might have been used in the proxy connect, but if we have got ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `missing`

```
/**
 * write any BODY bytes missing to the client, ignore the rest.
 */
```

[↑ Back to docs](rtsp_c_docs.md)

### `mode`

```
{
  /* write mode */
  (void)data;
```

[↑ Back to docs](rtsp_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_c_docs.md)

### `more`

```
 * @param is_eos   TRUE iff this is the last write
 * @param readmore out, TRUE iff complete buf was consumed and more data
 *                 is need...
```

[↑ Back to docs](rtsp_c_docs.md)

### `most`

```
   **/
  data->req.no_body = TRUE; /* most requests do not contain a body */
  switch(rtspreq) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `multi`

```
#include "sendf.h"
#include "multiif.h"
#include "http.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `multiif`

```
#include "sendf.h"
#include "multiif.h"
#include "http.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `multiple`

```
{
  /* If we receive multiple Transport response-headers, the linterleaved
     channels of each response header is recorded and used together for
```

[↑ Back to docs](rtsp_c_docs.md)

### `must`

```
        /* Respect section 4.4 of rfc2326: If the Content-Length header is
           absent, a length 0 must be assumed. */
        data->req.size = ...
```

[↑ Back to docs](rtsp_c_docs.md)


## N

### `NTLM`

```
  /*
   * Free userpwd now --- cannot reuse this for Negotiate and possibly NTLM
   * with basic and digest, it will be freed anyway by the next reque...
```

[↑ Back to docs](rtsp_c_docs.md)

### `NULL`

```
  rtsp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  rtsp_connect,                         /* co...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Negotiate`

```
  /*
   * Free userpwd now --- cannot reuse this for Negotiate and possibly NTLM
   * with basic and digest, it will be freed anyway by the next reque...
```

[↑ Back to docs](rtsp_c_docs.md)

### `New`

```
  if(rtspreq == RTSPREQ_SETUP && !p_transport) {
    /* New Transport: setting? */
    if(data->set.str[STRING_RTSP_TRANSPORT]) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `name`

```
  if(!data->state.first_host) {
    data->state.first_host = strdup(conn->host.name);
    if(!data->state.first_host)
```

[↑ Back to docs](rtsp_c_docs.md)

### `need`

```
 * @param readmore out, TRUE iff complete buf was consumed and more data
 *                 is needed
 */
```

[↑ Back to docs](rtsp_c_docs.md)

### `needed`

```
 * @param readmore out, TRUE iff complete buf was consumed and more data
 *                 is needed
 */
```

[↑ Back to docs](rtsp_c_docs.md)

### `network`

```
     (rtspc->state == RTP_PARSE_SKIP)) {
    /* In special mode RECEIVE, we just process one chunk of network
     * data, so we stop the transfer her...
```

[↑ Back to docs](rtsp_c_docs.md)

### `new`

```

      /* Copy the id substring into a new buffer */
      data->set.str[STRING_RTSP_SESSION_ID] = Curl_memdup0(start, idlen);
```

[↑ Back to docs](rtsp_c_docs.md)

### `next`

```
  /* Initialize the CSeq if not already done */
  if(data->state.rtsp_next_client_CSeq == 0)
    data->state.rtsp_next_client_CSeq = 1;
```

[↑ Back to docs](rtsp_c_docs.md)

### `no_body`

```
   **/
  data->req.no_body = TRUE; /* most requests do not contain a body */
  switch(rtspreq) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `non`

```

    /* Find the first non-space letter */
    start = header + 8;
```

[↑ Back to docs](rtsp_c_docs.md)

### `normal`

```
  /*
   * Rather than do a normal alloc line, keep the session_id unformatted
   * to make comparison easier
```

[↑ Back to docs](rtsp_c_docs.md)

### `not`

```

  /* Initialize the CSeq if not already done */
  if(data->state.rtsp_next_client_CSeq == 0)
```

[↑ Back to docs](rtsp_c_docs.md)

### `noted`

```
    /* if a request-body has been sent off, we make sure this progress is
       noted properly */
    Curl_pgrsSetUploadCounter(data, data->req.write...
```

[↑ Back to docs](rtsp_c_docs.md)

### `now`

```
  /*
   * Free userpwd now --- cannot reuse this for Negotiate and possibly NTLM
   * with basic and digest, it will be freed anyway by the next reque...
```

[↑ Back to docs](rtsp_c_docs.md)

### `number`

```
  if(rtsp && !status && !httpStatus) {
    /* Check the sequence numbers */
    long CSeq_sent = rtsp->CSeq_sent;
```

[↑ Back to docs](rtsp_c_docs.md)

### `numbers`

```
  if(rtsp && !status && !httpStatus) {
    /* Check the sequence numbers */
    long CSeq_sent = rtsp->CSeq_sent;
```

[↑ Back to docs](rtsp_c_docs.md)


## O

### `OPTIONS`

```
    return CURLE_BAD_FUNCTION_ARGUMENT;
  case RTSPREQ_OPTIONS:
    p_request = "OPTIONS";
```

[↑ Back to docs](rtsp_c_docs.md)

### `Only`

```
   * Range Header
   * Only applies to PLAY, PAUSE, RECORD
   *
```

[↑ Back to docs](rtsp_c_docs.md)

### `Otherwise`

```
     function and any configured CURLOPT_INTERLEAVEDATA to write out the RTP
     data. Otherwise, use the CURLOPT_WRITEFUNCTION with the CURLOPT_WRIT...
```

[↑ Back to docs](rtsp_c_docs.md)

### `off`

```
     rtspreq == RTSPREQ_GET_PARAMETER) {
    curl_off_t req_clen; /* request content length */

```

[↑ Back to docs](rtsp_c_docs.md)

### `one`

```
/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
static CURLcode ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `ongoing`

```

  /* If header parsing is not ongoing, extract RTP messages */
  if(!rtspc->in_header) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `only`

```
   interface and then we are always _sending_ a request and thus we wait for
   the single socket to become writable only */
static int rtsp_getsock_d...
```

[↑ Back to docs](rtsp_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_c_docs.md)

### `options`

```
  /*
   * Shared HTTP-like options
   */
```

[↑ Back to docs](rtsp_c_docs.md)

### `order`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `origin`

```
  /* Setup the first_* fields to allow auth details get sent
     to this origin */

```

[↑ Back to docs](rtsp_c_docs.md)

### `our`

```
        if(*pconsumed == 0) {
          /* We did not consume the initial '$' in our buffer, but had
           * it from an earlier call. We cannot u...
```

[↑ Back to docs](rtsp_c_docs.md)

### `out`

```
/*
 * Parse and write out an RTSP response.
 * @param data     the transfer
```

[↑ Back to docs](rtsp_c_docs.md)

### `over`

```
  /* we SHOULD have consumed all bytes, unless the response is borked.
   * In which case we write out the left over bytes, letting the client
   * wr...
```

[↑ Back to docs](rtsp_c_docs.md)


## P

### `PAUSE`

```
    break;
  case RTSPREQ_PAUSE:
    p_request = "PAUSE";
```

[↑ Back to docs](rtsp_c_docs.md)

### `PLAY`

```
    break;
  case RTSPREQ_PLAY:
    p_request = "PLAY";
```

[↑ Back to docs](rtsp_c_docs.md)

### `PORT_RTSP`

```
  ZERO_NULL,                            /* attach connection */
  PORT_RTSP,                            /* defport */
  CURLPROTO_RTSP,               ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `PROTOPT_NONE`

```
  CURLPROTO_RTSP,                       /* family */
  PROTOPT_NONE                          /* flags */
};
```

[↑ Back to docs](rtsp_c_docs.md)

### `Parse`

```
/*
 * Parse and write out an RTSP response.
 * @param data     the transfer
```

[↑ Back to docs](rtsp_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_accept`

```
  const char *p_session_id = NULL;
  const char *p_accept = NULL;
  const char *p_accept_encoding = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_accept_encoding`

```
  const char *p_accept = NULL;
  const char *p_accept_encoding = NULL;
  const char *p_range = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_proxyuserpwd`

```
  const char *p_uagent = NULL;
  const char *p_proxyuserpwd = NULL;
  const char *p_userpwd = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_range`

```
  const char *p_accept_encoding = NULL;
  const char *p_range = NULL;
  const char *p_referrer = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_referrer`

```
  const char *p_range = NULL;
  const char *p_referrer = NULL;
  const char *p_stream_uri = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_request`

```

  const char *p_request = NULL;
  const char *p_session_id = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_session_id`

```
  const char *p_request = NULL;
  const char *p_session_id = NULL;
  const char *p_accept = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_stream_uri`

```
  const char *p_referrer = NULL;
  const char *p_stream_uri = NULL;
  const char *p_transport = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_transport`

```
  const char *p_stream_uri = NULL;
  const char *p_transport = NULL;
  const char *p_uagent = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_uagent`

```
  const char *p_transport = NULL;
  const char *p_uagent = NULL;
  const char *p_proxyuserpwd = NULL;
```

[↑ Back to docs](rtsp_c_docs.md)

### `p_userpwd`

```
  const char *p_proxyuserpwd = NULL;
  const char *p_userpwd = NULL;

```

[↑ Back to docs](rtsp_c_docs.md)

### `packet`

```
  if(len == 0) {
    failf(data, "Cannot write a 0 size RTP packet.");
    return CURLE_WRITE_ERROR;
```

[↑ Back to docs](rtsp_c_docs.md)

### `param`

```
 * Parse and write out an RTSP response.
 * @param data     the transfer
 * @param conn     the connection
```

[↑ Back to docs](rtsp_c_docs.md)

### `parameter`

```
                                 STRCONST("Content-Type: "
                                          "text/parameters\r\n"));
          if(result)
```

[↑ Back to docs](rtsp_c_docs.md)

### `parameters`

```
                                 STRCONST("Content-Type: "
                                          "text/parameters\r\n"));
          if(result)
```

[↑ Back to docs](rtsp_c_docs.md)

### `parse`

```
static
CURLcode rtsp_parse_transport(struct Curl_easy *data, const char *transport);

```

[↑ Back to docs](rtsp_c_docs.md)

### `parsing`

```

  /* If header parsing is not ongoing, extract RTP messages */
  if(!rtspc->in_header) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_c_docs.md)

### `pause`

```
  if(CURL_WRITEFUNC_PAUSE == wrote) {
    failf(data, "Cannot pause RTP");
    return CURLE_WRITE_ERROR;
```

[↑ Back to docs](rtsp_c_docs.md)

### `pconsumed`

```
                                     size_t blen,
                                     size_t *pconsumed)
{
```

[↑ Back to docs](rtsp_c_docs.md)

### `pending`

```
  if(checks_to_perform & CONNCHECK_ISDEAD) {
    bool input_pending;
    if(!Curl_conn_is_alive(data, conn, &input_pending))
```

[↑ Back to docs](rtsp_c_docs.md)

### `perform_getsock`

```
  ZERO_NULL,                            /* domore_getsock */
  ZERO_NULL,                            /* perform_getsock */
  rtsp_disconnect,         ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rtsp_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rtsp_c_docs.md)

### `plen`

```
      if(data->set.postfields) {
        size_t plen = strlen(data->set.postfields);
        req_clen = (curl_off_t)plen;
```

[↑ Back to docs](rtsp_c_docs.md)

### `pointer`

```

  /* Setup the 'p_request' pointer to the proper p_request string
   * Since all RTSP requests are included here, there is no need to
```

[↑ Back to docs](rtsp_c_docs.md)

### `possible`

```
      if(blen && buf[0] == '$') {
        /* possible start of an RTP message, buffer */
        if(skip_len) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `possibly`

```
  /*
   * Free userpwd now --- cannot reuse this for Negotiate and possibly NTLM
   * with basic and digest, it will be freed anyway by the next reque...
```

[↑ Back to docs](rtsp_c_docs.md)

### `postfields`

```
    else {
      if(data->set.postfields) {
        size_t plen = strlen(data->set.postfields);
```

[↑ Back to docs](rtsp_c_docs.md)

### `prefix`

```
            if(*pconsumed) {
              DEBUGF(infof(data, "RTP rtsp_filter_rtp[SKIP] RTSP/ prefix, "
                           "skipping %zd byte...
```

[↑ Back to docs](rtsp_c_docs.md)

### `premature`

```
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
static CURLcode rtsp_done(struct Curl_easy *data, CURLcode, bool premature);
static CURLc...
```

[↑ Back to docs](rtsp_c_docs.md)

### `previously`

```
     it might have been used in the proxy connect, but if we have got a header
     with the user-agent string specified, we erase the previously made...
```

[↑ Back to docs](rtsp_c_docs.md)

### `probably`

```
    if(req_clen > 0) {
      /* As stated in the http comments, it is probably not wise to
       * actually set a custom Content-Length in the header...
```

[↑ Back to docs](rtsp_c_docs.md)

### `process`

```
     (rtspc->state == RTP_PARSE_SKIP)) {
    /* In special mode RECEIVE, we just process one chunk of network
     * data, so we stop the transfer her...
```

[↑ Back to docs](rtsp_c_docs.md)

### `progress`

```
#include "url.h"
#include "progress.h"
#include "rtsp.h"
```

[↑ Back to docs](rtsp_c_docs.md)

### `proper`

```

  /* Setup the 'p_request' pointer to the proper p_request string
   * Since all RTSP requests are included here, there is no need to
```

[↑ Back to docs](rtsp_c_docs.md)

### `properly`

```
    /* if a request-body has been sent off, we make sure this progress is
       noted properly */
    Curl_pgrsSetUploadCounter(data, data->req.write...
```

[↑ Back to docs](rtsp_c_docs.md)

### `proto`

```

/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](rtsp_c_docs.md)

### `proto_getsock`

```
  ZERO_NULL,                            /* doing */
  ZERO_NULL,                            /* proto_getsock */
  rtsp_getsock_do,                    ...
```

[↑ Back to docs](rtsp_c_docs.md)

### `protocol`

```

/* protocol-specific functions set up to be called by the main engine */
static CURLcode rtsp_do(struct Curl_easy *data, bool *done);
```

[↑ Back to docs](rtsp_c_docs.md)


## R

### `RECEIVE`

```
  /* Bypass HTTP empty-reply checks on receive */
  if(data->set.rtspreq == RTSPREQ_RECEIVE)
    premature = TRUE;
```

[↑ Back to docs](rtsp_c_docs.md)

### `RECORD`

```
    break;
  case RTSPREQ_RECORD:
    p_request = "RECORD";
```

[↑ Back to docs](rtsp_c_docs.md)

### `RFC`

```
     * Allow any non whitespace content, up to the field separator or end of
     * line. RFC 2326 is not 100% clear on the session ID and for example...
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTP`

```

#define RTP_PKT_LENGTH(p) ((((unsigned int)((unsigned char)((p)[2]))) << 8) | \
                            ((unsigned int)((unsigned char)((p)[3])))...
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTP_PARSE_CHANNEL`

```
        --blen;
        rtspc->state = RTP_PARSE_CHANNEL;
      }
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTP_PARSE_DATA`

```
      rtspc->rtp_len = RTP_PKT_LENGTH(rtp_buf) + 4;
      rtspc->state = RTP_PARSE_DATA;
      break;
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTP_PARSE_LEN`

```
      --blen;
      rtspc->state = RTP_PARSE_LEN;
      break;
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTP_PARSE_SKIP`

```

    case RTP_PARSE_SKIP: {
      DEBUGASSERT(Curl_dyn_len(&rtspc->buf) == 0);
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTP_PKT_LENGTH`

```

#define RTP_PKT_LENGTH(p) ((((unsigned int)((unsigned char)((p)[2]))) << 8) | \
                            ((unsigned int)((unsigned char)((p)[3])))...
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSP`

```

#if !defined(CURL_DISABLE_RTSP) && !defined(USE_HYPER)

```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_ANNOUNCE`

```
    break;
  case RTSPREQ_ANNOUNCE:
    p_request = "ANNOUNCE";
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_DESCRIBE`

```
    break;
  case RTSPREQ_DESCRIBE:
    p_request = "DESCRIBE";
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_GET_PARAMETER`

```
    break;
  case RTSPREQ_GET_PARAMETER:
    /* GET_PARAMETER's no_body status is determined later */
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_LAST`

```
    break;
  case RTSPREQ_LAST:
    failf(data, "Got invalid RTSP request: RTSPREQ_LAST");
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_OPTIONS`

```
    return CURLE_BAD_FUNCTION_ARGUMENT;
  case RTSPREQ_OPTIONS:
    p_request = "OPTIONS";
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_PAUSE`

```
    break;
  case RTSPREQ_PAUSE:
    p_request = "PAUSE";
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_PLAY`

```
    break;
  case RTSPREQ_PLAY:
    p_request = "PLAY";
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_RECEIVE`

```
  /* Bypass HTTP empty-reply checks on receive */
  if(data->set.rtspreq == RTSPREQ_RECEIVE)
    premature = TRUE;
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_RECORD`

```
    break;
  case RTSPREQ_RECORD:
    p_request = "RECORD";
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_SETUP`

```
    break;
  case RTSPREQ_SETUP:
    p_request = "SETUP";
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_SET_PARAMETER`

```
    break;
  case RTSPREQ_SET_PARAMETER:
    p_request = "SET_PARAMETER";
```

[↑ Back to docs](rtsp_c_docs.md)

### `RTSPREQ_TEARDOWN`

```
    break;
  case RTSPREQ_TEARDOWN:
    p_request = "TEARDOWN";
```

[↑ Back to docs](rtsp_c_docs.md)

### `Range`

```
  /*
   * Range Header
   * Only applies to PLAY, PAUSE, RECORD
```

[↑ Back to docs](rtsp_c_docs.md)

### `Rather`

```
  /*
   * Rather than do a normal alloc line, keep the session_id unformatted
   * to make comparison easier
```

[↑ Back to docs](rtsp_c_docs.md)

### `Receive`

```
       (data->conn->proto.rtspc.rtp_channel == -1)) {
      infof(data, "Got an RTP Receive with a CSeq of %ld", CSeq_recv);
    }
```

[↑ Back to docs](rtsp_c_docs.md)

### `Referer`

```
  Curl_safefree(data->state.aptr.ref);
  if(data->state.referer && !Curl_checkheaders(data, STRCONST("Referer")))
    data->state.aptr.ref = aprintf("...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Referrer`

```

  /* Referrer */
  Curl_safefree(data->state.aptr.ref);
```

[↑ Back to docs](rtsp_c_docs.md)

### `Refusing`

```
                                RTSPREQ_SETUP))) {
    failf(data, "Refusing to issue an RTSP request [%s] without a session ID.",
          p_request...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Request`

```
    Curl_dyn_addf(&req_buffer,
                  "%s %s RTSP/1.0\r\n" /* Request Stream-URI RTSP/1.0 */
                  "CSeq: %ld\r\n", /* CSeq */
```

[↑ Back to docs](rtsp_c_docs.md)

### `Respect`

```
      if(data->req.size <= -1) {
        /* Respect section 4.4 of rfc2326: If the Content-Length header is
           absent, a length 0 must be assu...
```

[↑ Back to docs](rtsp_c_docs.md)


## S

### `SETUP`

```
    break;
  case RTSPREQ_SETUP:
    p_request = "SETUP";
```

[↑ Back to docs](rtsp_c_docs.md)

### `SET_PARAMETER`

```
    break;
  case RTSPREQ_SET_PARAMETER:
    p_request = "SET_PARAMETER";
```

[↑ Back to docs](rtsp_c_docs.md)

### `SHOULD`

```
    data->req.done = FALSE;
  /* we SHOULD have consumed all bytes, unless the response is borked.
   * In which case we write out the left over bytes...
```

[↑ Back to docs](rtsp_c_docs.md)

### `SKIP`

```

    case RTP_PARSE_SKIP: {
      DEBUGASSERT(Curl_dyn_len(&rtspc->buf) == 0);
```

[↑ Back to docs](rtsp_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `STRCONST`

```
  /* Transport Header for SETUP requests */
  p_transport = Curl_checkheaders(data, STRCONST("Transport"));
  if(rtspreq == RTSPREQ_SETUP && !p_transp...
```

[↑ Back to docs](rtsp_c_docs.md)

### `STRING_ENCODING`

```
    if(!Curl_checkheaders(data, STRCONST("Accept-Encoding")) &&
       data->set.str[STRING_ENCODING]) {
      Curl_safefree(data->state.aptr.accept_e...
```

[↑ Back to docs](rtsp_c_docs.md)

### `STRING_RTSP_SESSION_ID`

```

  p_session_id = data->set.str[STRING_RTSP_SESSION_ID];
  if(!p_session_id &&
```

[↑ Back to docs](rtsp_c_docs.md)

### `STRING_RTSP_STREAM_URI`

```
  /* Stream URI. Default to server '*' if not specified */
  if(data->set.str[STRING_RTSP_STREAM_URI]) {
    p_stream_uri = data->set.str[STRING_RTSP_...
```

[↑ Back to docs](rtsp_c_docs.md)

### `STRING_RTSP_TRANSPORT`

```
    /* New Transport: setting? */
    if(data->set.str[STRING_RTSP_TRANSPORT]) {
      Curl_safefree(data->state.aptr.rtsp_transport);
```

[↑ Back to docs](rtsp_c_docs.md)

### `STRING_USERAGENT`

```
  else if(!Curl_checkheaders(data, STRCONST("User-Agent")) &&
          data->set.str[STRING_USERAGENT]) {
    p_uagent = data->state.aptr.uagent;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Sanity`

```
  /*
   * Sanity check the custom headers
   */
```

[↑ Back to docs](rtsp_c_docs.md)

### `Session`

```
  }
  if(Curl_checkheaders(data, STRCONST("Session"))) {
    failf(data, "Session ID cannot be set as a custom header.");
```

[↑ Back to docs](rtsp_c_docs.md)

### `Setup`

```

  /* Setup the first_* fields to allow auth details get sent
     to this origin */
```

[↑ Back to docs](rtsp_c_docs.md)

### `Shared`

```
  /*
   * Shared HTTP-like options
   */
```

[↑ Back to docs](rtsp_c_docs.md)

### `Since`

```
  /* Setup the 'p_request' pointer to the proper p_request string
   * Since all RTSP requests are included here, there is no need to
   * support cus...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](rtsp_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](rtsp_c_docs.md)

### `Stream`

```

  /* Stream URI. Default to server '*' if not specified */
  if(data->set.str[STRING_RTSP_STREAM_URI]) {
```

[↑ Back to docs](rtsp_c_docs.md)


## T

### `TCP`

```
     subsequent data validity checks.*/
  /* e.g.: ' RTP/AVP/TCP;unicast;interleaved=5-6' */
  const char *start, *end;
```

[↑ Back to docs](rtsp_c_docs.md)

### `TEARDOWN`

```
    break;
  case RTSPREQ_TEARDOWN:
    p_request = "TEARDOWN";
```

[↑ Back to docs](rtsp_c_docs.md)

### `TRUE`

```
 * @param blen     amount of data in buf
 * @param is_eos   TRUE iff this is the last write
 * @param readmore out, TRUE iff complete buf was consumed...
```

[↑ Back to docs](rtsp_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](rtsp_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](rtsp_c_docs.md)

### `Transport`

```

  /* Transport Header for SETUP requests */
  p_transport = Curl_checkheaders(data, STRCONST("Transport"));
```

[↑ Back to docs](rtsp_c_docs.md)

### `Treat`

```
    p_request = "";
    /* Treat interleaved RTP as body */
    data->req.no_body = FALSE;
```

[↑ Back to docs](rtsp_c_docs.md)

### `Type`

```
         rtspreq == RTSPREQ_GET_PARAMETER) {
        if(!Curl_checkheaders(data, STRCONST("Content-Type"))) {
          result = Curl_dyn_addn(&req_bu...
```

[↑ Back to docs](rtsp_c_docs.md)


## U

### `URI`

```

  /* Stream URI. Default to server '*' if not specified */
  if(data->set.str[STRING_RTSP_STREAM_URI]) {
```

[↑ Back to docs](rtsp_c_docs.md)

### `USE_HYPER`

```

#if !defined(CURL_DISABLE_RTSP) && !defined(USE_HYPER)

```

[↑ Back to docs](rtsp_c_docs.md)

### `Unable`

```
    else {
      failf(data, "Unable to read the CSeq header: [%s]", header);
      return CURLE_RTSP_CSEQ_ERROR;
```

[↑ Back to docs](rtsp_c_docs.md)

### `User`

```

  /* The User-Agent string might have been allocated in url.c already, because
     it might have been used in the proxy connect, but if we have got ...
```

[↑ Back to docs](rtsp_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rtsp_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](rtsp_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](rtsp_c_docs.md)


## Z

### `ZERO_NULL`

```
  rtsp_done,                            /* done */
  ZERO_NULL,                            /* do_more */
  rtsp_connect,                         /* co...
```

[↑ Back to docs](rtsp_c_docs.md)


## _

### `_sending_`

```
/* this returns the socket to wait for in the DO and DOING state for the multi
   interface and then we are always _sending_ a request and thus we wai...
```

[↑ Back to docs](rtsp_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
