# Keywords Index: http.c

**Source:** `third_party/curl/lib/http.c`
**Total Keywords:** 500

---


## A

### `ALPN`

```
  CURLPROTO_HTTP,                       /* family */
  PROTOPT_SSL | PROTOPT_CREDSPERREQUEST | PROTOPT_ALPN | /* flags */
  PROTOPT_USERPWDCTRL
```

[↑ Back to docs](http_c_docs.md)

### `ALPN_h1`

```
      enum alpnid id = (conn->httpversion == 30)? ALPN_h3 :
                         (conn->httpversion == 20) ? ALPN_h2 : ALPN_h1;
      return Curl_...
```

[↑ Back to docs](http_c_docs.md)

### `ALPN_h2`

```
      enum alpnid id = (conn->httpversion == 30)? ALPN_h3 :
                         (conn->httpversion == 20) ? ALPN_h2 : ALPN_h1;
      return Curl_...
```

[↑ Back to docs](http_c_docs.md)

### `ALPN_h3`

```
      /* the ALPN of the current request */
      enum alpnid id = (conn->httpversion == 30)? ALPN_h3 :
                         (conn->httpversion ==...
```

[↑ Back to docs](http_c_docs.md)

### `AND`

```
      data->req.deductheadercount) <= 0) {
    /* If this connection is not simply closed to be retried, AND nothing was
       read from the HTTP ser...
```

[↑ Back to docs](http_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](http_c_docs.md)

### `AWAITING_CONTINUE`

```
     * a timeout on our side */
    DEBUGF(infof(data, "cr_exp100_read, start AWAITING_CONTINUE"));
    ctx->state = EXP100_AWAITING_CONTINUE;
```

[↑ Back to docs](http_c_docs.md)

### `AWS_SIGV4`

```
#ifndef CURL_DISABLE_AWS
  else if(avail & CURLAUTH_AWS_SIGV4)
    pick->picked = CURLAUTH_AWS_SIGV4;
```

[↑ Back to docs](http_c_docs.md)

### `Abort`

```
    if(conn->bits.close) {
      /* Abort after the headers if "follow Location" is set
         and we are set to close anyway. */
```

[↑ Back to docs](http_c_docs.md)

### `Accept`

```
  char *altused = NULL;
  const char *p_accept;      /* Accept: string */

```

[↑ Back to docs](http_c_docs.md)

### `Add`

```

  /* Add collecting of headers written to client. For a new connection,
   * we might have done that already, but reuse
```

[↑ Back to docs](http_c_docs.md)

### `After`

```
  case 'R':
    v = HD_VAL(hd, hdlen, "Retry-After:");
    if(v) {
```

[↑ Back to docs](http_c_docs.md)

### `Agent`

```
{
  /* The User-Agent string might have been allocated in url.c already, because
     it might have been used in the proxy connect, but if we have got...
```

[↑ Back to docs](http_c_docs.md)

### `Alive`

```
                                           STRCONST("Proxy-Connection")))?
                  "Proxy-Connection: Keep-Alive\r\n":"",
#else
```

[↑ Back to docs](http_c_docs.md)

### `All`

```
  /*
  ** All we have left to deal with is 401 and 407
  */
```

[↑ Back to docs](http_c_docs.md)

### `Alt`

```
#ifndef CURL_DISABLE_ALTSVC
  if(conn->bits.altused && !Curl_checkheaders(data, STRCONST("Alt-Used"))) {
    altused = aprintf("Alt-Used: %s:%d\r\n",
```

[↑ Back to docs](http_c_docs.md)

### `Always`

```

  /* Always consider the DO phase done after this function call, even if there
     may be parts of the request that are not yet sent, since we can d...
```

[↑ Back to docs](http_c_docs.md)

### `Any`

```
  /*
  ** Any code < 400 is never terminal.
  */
```

[↑ Back to docs](http_c_docs.md)

### `Append`

```
/*
 * Append the request-target to the HTTP request
 */
```

[↑ Back to docs](http_c_docs.md)

### `Assume`

```
       signal the end of the document. */
    infof(data, "no chunk, no close, no size. Assume close to "
          "signal end");
```

[↑ Back to docs](http_c_docs.md)

### `Auth`

```
/*
 * http_output_basic() sets up an Authorization: header (or the proxy version)
 * for HTTP Basic authentication.
```

[↑ Back to docs](http_c_docs.md)

### `Authenticate`

```
/*
 * Curl_http_input_auth() deals with Proxy-Authenticate: and WWW-Authenticate:
 * headers. They are dealt with both in the transfer.c main loop and...
```

[↑ Back to docs](http_c_docs.md)

### `Authentication`

```
            else {
              infof(data, "Authentication problem. Ignoring this.");
              data->state.authproblem = TRUE;
```

[↑ Back to docs](http_c_docs.md)

### `Authorization`

```
/*
 * http_output_basic() sets up an Authorization: header (or the proxy version)
 * for HTTP Basic authentication.
```

[↑ Back to docs](http_c_docs.md)

### `Avoid`

```
  *announced_exp100 = FALSE;
  /* Avoid Expect: 100-continue if Upgrade: is used */
  if(data->req.upgr101 != UPGR101_INIT)
```

[↑ Back to docs](http_c_docs.md)


## B

### `BETTER`

```
/*
 * Determine if we should use HTTP 1.1 (OR BETTER) for this request. Reasons
 * to avoid it include:
```

[↑ Back to docs](http_c_docs.md)

### `BODY`

```
      /* Read and seek body only. */
      data->state.mimepost->flags |= MIME_BODY_ONLY;

```

[↑ Back to docs](http_c_docs.md)

### `BUNDLE_MULTIPLEX`

```
       of the protocol */
    conn->bundle->multiuse = BUNDLE_MULTIPLEX;
  }
```

[↑ Back to docs](http_c_docs.md)

### `BUNDLE_NO_MULTIUSE`

```
  if(conn->httpversion < 20) {
    conn->bundle->multiuse = BUNDLE_NO_MULTIUSE;
  }
```

[↑ Back to docs](http_c_docs.md)

### `Bail`

```
       * This is meant to get the size of the present remote-file by itself.
       * We do not support this now. Bail out!
       */
```

[↑ Back to docs](http_c_docs.md)

### `Basic`

```
 * http_output_basic() sets up an Authorization: header (or the proxy version)
 * for HTTP Basic authentication.
 *
```

[↑ Back to docs](http_c_docs.md)

### `Bearer`

```
 * http_output_bearer() sets up an Authorization: header
 * for HTTP Bearer authentication.
 *
```

[↑ Back to docs](http_c_docs.md)

### `But`

```

    /* The path sent to the proxy is in fact the entire URL. But if the remote
       host is a IDN-name, we must make sure that the request we produ...
```

[↑ Back to docs](http_c_docs.md)


## C

### `CLIENTWRITE_1XX`

```
  writetype = CLIENTWRITE_HEADER |
    ((data->req.httpcode/100 == 1) ? CLIENTWRITE_1XX : 0);

```

[↑ Back to docs](http_c_docs.md)

### `CLIENTWRITE_BODY`

```
  if(!result && is_eos) {
    result = Curl_client_write(data, (CLIENTWRITE_BODY|CLIENTWRITE_EOS),
                               &tmp, 0);
```

[↑ Back to docs](http_c_docs.md)

### `CLIENTWRITE_EOS`

```
  if(!result && is_eos) {
    result = Curl_client_write(data, (CLIENTWRITE_BODY|CLIENTWRITE_EOS),
                               &tmp, 0);
```

[↑ Back to docs](http_c_docs.md)

### `CLIENTWRITE_HEADER`

```

  writetype = CLIENTWRITE_HEADER |
    ((data->req.httpcode/100 == 1) ? CLIENTWRITE_1XX : 0);
```

[↑ Back to docs](http_c_docs.md)

### `CLIENTWRITE_STATUS`

```
        return result;
      writetype |= CLIENTWRITE_STATUS;
    }
```

[↑ Back to docs](http_c_docs.md)

### `CONNECT`

```
 * headers. They are dealt with both in the transfer.c main loop and in the
 * proxy CONNECT loop.
 */
```

[↑ Back to docs](http_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](http_c_docs.md)

### `CRLF`

```
  /* find the end of the header line */
  end = strchr(start, '\r'); /* lines end with CRLF */
  if(!end) {
```

[↑ Back to docs](http_c_docs.md)

### `CURLAUTH_AWS_SIGV4`

```
#ifndef CURL_DISABLE_AWS
  else if(avail & CURLAUTH_AWS_SIGV4)
    pick->picked = CURLAUTH_AWS_SIGV4;
```

[↑ Back to docs](http_c_docs.md)

### `CURLAUTH_BASIC`

```
#ifndef CURL_DISABLE_BASIC_AUTH
  else if(avail & CURLAUTH_BASIC)
    pick->picked = CURLAUTH_BASIC;
```

[↑ Back to docs](http_c_docs.md)

### `CURLAUTH_BEARER`

```
#ifndef CURL_DISABLE_BEARER_AUTH
  else if(avail & CURLAUTH_BEARER)
    pick->picked = CURLAUTH_BEARER;
```

[↑ Back to docs](http_c_docs.md)

### `CURLAUTH_DIGEST`

```
#ifndef CURL_DISABLE_DIGEST_AUTH
  else if(avail & CURLAUTH_DIGEST)
    pick->picked = CURLAUTH_DIGEST;
```

[↑ Back to docs](http_c_docs.md)

### `CURLAUTH_NEGOTIATE`

```
     of preference in case of the existence of multiple accepted types. */
  if(avail & CURLAUTH_NEGOTIATE)
    pick->picked = CURLAUTH_NEGOTIATE;
```

[↑ Back to docs](http_c_docs.md)

### `CURLAUTH_NONE`

```
  }
  pick->avail = CURLAUTH_NONE; /* clear it here */

```

[↑ Back to docs](http_c_docs.md)

### `CURLAUTH_NTLM`

```
#endif
  else if(avail & CURLAUTH_NTLM)
    pick->picked = CURLAUTH_NTLM;
```

[↑ Back to docs](http_c_docs.md)

### `CURLAUTH_PICKNONE`

```
  else {
    pick->picked = CURLAUTH_PICKNONE; /* we select to use nothing */
    picked = FALSE;
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    DEBUGF(infof(data, "invalid time condition"));
    return CURLE_BAD_FUNCTION_ARGUMENT;

```

[↑ Back to docs](http_c_docs.md)

### `CURLE_FILESIZE_EXCEEDED`

```
          failf(data, "Maximum file size exceeded");
          return CURLE_FILESIZE_EXCEEDED;
        }
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_GOT_NOTHING`

```
    streamclose(conn, "Empty reply from server");
    return CURLE_GOT_NOTHING;
  }
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_HTTP_RETURNED_ERROR`

```
  if(data->state.authproblem)
    return data->set.http_fail_on_error?CURLE_HTTP_RETURNED_ERROR:CURLE_OK;

```

[↑ Back to docs](http_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
#else
    return CURLE_NOT_BUILT_IN;
#endif
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!out)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](http_c_docs.md)

### `CURLE_RANGE_ERROR`

```
          "byte ranges. Cannot resume.");
    return CURLE_RANGE_ERROR;
  }
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_READ_ERROR`

```
    *eos = FALSE;
    return CURLE_READ_ERROR;
  case EXP100_AWAITING_CONTINUE:
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_RECV_ERROR`

```
    failf(data, "Too large response headers: %zu > %u", bad, max);
    return CURLE_RECV_ERROR;
  }
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```
  if(!authorization) {
    result = CURLE_REMOTE_ACCESS_DENIED;
    goto fail;
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_TOO_LARGE`

```
fail:
  if(CURLE_TOO_LARGE == result)
    failf(data, "HTTP request too large");
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
            conn->httpversion/10, k->httpversion/10);
      return CURLE_UNSUPPORTED_PROTOCOL;
    }
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_UPLOAD_FAILED`

```
        failf(data, "Chunky upload is not supported by HTTP 1.0");
        return CURLE_UPLOAD_FAILED;
      }
```

[↑ Back to docs](http_c_docs.md)

### `CURLE_URL_MALFORMAT`

```
  CURLUcode uc;
  CURLcode result = CURLE_URL_MALFORMAT;

```

[↑ Back to docs](http_c_docs.md)

### `CURLE_WEIRD_SERVER_REPLY`

```
        failf(data, "Invalid Content-Length: value");
        return CURLE_WEIRD_SERVER_REPLY;
      }
```

[↑ Back to docs](http_c_docs.md)

### `CURLINFO_HEADER_IN`

```
   */
  Curl_debug(data, CURLINFO_HEADER_IN, (char *)hd, hdlen);

```

[↑ Back to docs](http_c_docs.md)

### `CURLMIN`

```
{
  size_t ch = CURLMIN(strlen(prefix), len);
  return curl_strnequal(prefix, buffer, ch);
```

[↑ Back to docs](http_c_docs.md)

### `CURLPROTO_FTP`

```
  const char *request;
  if((conn->handler->protocol&(PROTO_FAMILY_HTTP|CURLPROTO_FTP)) &&
     data->state.upload)
```

[↑ Back to docs](http_c_docs.md)

### `CURLPROTO_HTTP`

```
  PORT_HTTP,                            /* defport */
  CURLPROTO_HTTP,                       /* protocol */
  CURLPROTO_HTTP,                       /...
```

[↑ Back to docs](http_c_docs.md)

### `CURLPROTO_HTTPS`

```
  PORT_HTTPS,                           /* defport */
  CURLPROTO_HTTPS,                      /* protocol */
  CURLPROTO_HTTP,                       /...
```

[↑ Back to docs](http_c_docs.md)

### `CURLPROTO_RTSP`

```
#ifndef CURL_DISABLE_RTSP
  if(conn->handler->protocol & CURLPROTO_RTSP)
    return checkrtspprefix(data, s, len);
```

[↑ Back to docs](http_c_docs.md)

### `CURLPROTO_WS`

```

    if(((conn->given->protocol&(CURLPROTO_HTTPS|CURLPROTO_WSS)) &&
        (conn->remote_port == PORT_HTTPS)) ||
```

[↑ Back to docs](http_c_docs.md)

### `CURLPROTO_WSS`

```

    if(((conn->given->protocol&(CURLPROTO_HTTPS|CURLPROTO_WSS)) &&
        (conn->remote_port == PORT_HTTPS)) ||
```

[↑ Back to docs](http_c_docs.md)

### `CURLU`

```
    /* and no fragment part */
    CURLUcode uc;
    char *url;
```

[↑ Back to docs](http_c_docs.md)

### `CURLUE_NO_HOST`

```
  uc = curl_url_get(url, CURLUPART_HOST, &host, 0);
  if(uc && uc != CURLUE_NO_HOST)
    goto out;
```

[↑ Back to docs](http_c_docs.md)

### `CURLUE_NO_PASSWORD`

```
    uc = curl_url_get(url, CURLUPART_PASSWORD, &pass, 0);
    if(uc && uc != CURLUE_NO_PASSWORD)
      goto out;
```

[↑ Back to docs](http_c_docs.md)

### `CURLUE_NO_PORT`

```
  uc = curl_url_get(url, CURLUPART_PORT, &port, CURLU_NO_DEFAULT_PORT);
  if(uc && uc != CURLUE_NO_PORT)
    goto out;
```

[↑ Back to docs](http_c_docs.md)

### `CURLUE_NO_QUERY`

```
  uc = curl_url_get(url, CURLUPART_QUERY, &query, 0);
  if(uc && uc != CURLUE_NO_QUERY)
    goto out;
```

[↑ Back to docs](http_c_docs.md)

### `CURLUE_NO_SCHEME`

```
  uc = curl_url_get(url, CURLUPART_SCHEME, &req->scheme, 0);
  if(uc && uc != CURLUE_NO_SCHEME)
    goto out;
```

[↑ Back to docs](http_c_docs.md)

### `CURLUE_NO_USER`

```
  uc = curl_url_get(url, CURLUPART_USER, &user, 0);
  if(uc && uc != CURLUE_NO_USER)
    goto out;
```

[↑ Back to docs](http_c_docs.md)

### `CURLUPART_FRAGMENT`

```
    }
    uc = curl_url_set(h, CURLUPART_FRAGMENT, NULL, 0);
    if(uc) {
```

[↑ Back to docs](http_c_docs.md)

### `CURLUPART_HOST`

```
    if(conn->host.dispname != conn->host.name) {
      uc = curl_url_set(h, CURLUPART_HOST, conn->host.name, 0);
      if(uc) {
```

[↑ Back to docs](http_c_docs.md)

### `CURLUPART_PASSWORD`

```
      }
      uc = curl_url_set(h, CURLUPART_PASSWORD, NULL, 0);
      if(uc) {
```

[↑ Back to docs](http_c_docs.md)

### `CURLUPART_PATH`

```

  uc = curl_url_get(url, CURLUPART_PATH, &path, CURLU_PATH_AS_IS);
  if(uc)
```

[↑ Back to docs](http_c_docs.md)

### `CURLUPART_PORT`

```

  uc = curl_url_get(url, CURLUPART_PORT, &port, CURLU_NO_DEFAULT_PORT);
  if(uc && uc != CURLUE_NO_PORT)
```

[↑ Back to docs](http_c_docs.md)

### `CURLUPART_QUERY`

```
    goto out;
  uc = curl_url_get(url, CURLUPART_QUERY, &query, 0);
  if(uc && uc != CURLUE_NO_QUERY)
```

[↑ Back to docs](http_c_docs.md)

### `CURLUPART_SCHEME`

```

  uc = curl_url_get(url, CURLUPART_SCHEME, &req->scheme, 0);
  if(uc && uc != CURLUE_NO_SCHEME)
```

[↑ Back to docs](http_c_docs.md)

### `CURLUPART_URL`

```
    /* Extract the URL to use in the request. */
    uc = curl_url_get(h, CURLUPART_URL, &url, CURLU_NO_DEFAULT_PORT);
    if(uc) {
```

[↑ Back to docs](http_c_docs.md)

### `CURLUPART_USER`

```
      /* when getting HTTP, we do not want the userinfo the URL */
      uc = curl_url_set(h, CURLUPART_USER, NULL, 0);
      if(uc) {
```

[↑ Back to docs](http_c_docs.md)

### `CURLU_NO_DEFAULT_PORT`

```
    /* Extract the URL to use in the request. */
    uc = curl_url_get(h, CURLUPART_URL, &url, CURLU_NO_DEFAULT_PORT);
    if(uc) {
```

[↑ Back to docs](http_c_docs.md)

### `CURLU_PATH_AS_IS`

```

  uc = curl_url_get(url, CURLUPART_PATH, &path, CURLU_PATH_AS_IS);
  if(uc)
```

[↑ Back to docs](http_c_docs.md)

### `CURLUcode`

```
    /* and no fragment part */
    CURLUcode uc;
    char *url;
```

[↑ Back to docs](http_c_docs.md)

### `CURL_ALTSVC_HTTP`

```
          /* allow debug builds to circumvent the HTTPS restriction */
          getenv("CURL_ALTSVC_HTTP")
#else
```

[↑ Back to docs](http_c_docs.md)

### `CURL_CR_PROTOCOL`

```
  result = Curl_creader_create(&reader, data, &cr_exp100,
                               CURL_CR_PROTOCOL);
  if(!result)
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_ALTSVC`

```

#ifndef CURL_DISABLE_ALTSVC
  if(conn->bits.altused && !Curl_checkheaders(data, STRCONST("Alt-Used"))) {
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_AWS`

```
#endif
#ifndef CURL_DISABLE_AWS
  else if(avail & CURLAUTH_AWS_SIGV4)
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_BASIC_AUTH`

```

#ifndef CURL_DISABLE_BASIC_AUTH
/*
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_BEARER_AUTH`

```

#ifndef CURL_DISABLE_BEARER_AUTH
/*
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_COOKIES`

```
             strcasecompare(data->state.first_host, conn->host.name))) {
#if !defined(CURL_DISABLE_COOKIES)
    /* If we have a given custom Host: hea...
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```
#endif
#ifndef CURL_DISABLE_DIGEST_AUTH
  else if(avail & CURLAUTH_DIGEST)
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_FORM_API`

```

#if !defined(CURL_DISABLE_MIME) || !defined(CURL_DISABLE_FORM_API)
static CURLcode set_post_reader(struct Curl_easy *data, Curl_HttpReq httpreq)
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_HSTS`

```
#endif
#ifndef CURL_DISABLE_HSTS
    /* If enabled, the header is incoming and this is over HTTPS */
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_HTTP`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_HTTP_AUTH`

```

#ifndef CURL_DISABLE_HTTP_AUTH

```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_MIME`

```

#if !defined(CURL_DISABLE_MIME) || !defined(CURL_DISABLE_FORM_API)
static CURLcode set_post_reader(struct Curl_easy *data, Curl_HttpReq httpreq)
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_NETRC`

```
  if(Curl_auth_allowed_to_host(data)
#ifndef CURL_DISABLE_NETRC
     || conn->bits.netrc
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_PARSEDATE`

```

#ifndef CURL_DISABLE_PARSEDATE
CURLcode Curl_add_timecondition(struct Curl_easy *data,
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#ifndef CURL_DISABLE_PROXY
/*
```

[↑ Back to docs](http_c_docs.md)

### `CURL_DISABLE_RTSP`

```

#ifndef CURL_DISABLE_RTSP
static statusline
```

[↑ Back to docs](http_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
      infof(data, "%s%sclose instead of sending %"
        CURL_FORMAT_CURL_OFF_T " more bytes",
        ongoing_auth? ongoing_auth : "",
```

[↑ Back to docs](http_c_docs.md)

### `CURL_HSTS_HTTP`

```
           /* allow debug builds to circumvent the HTTPS restriction */
           getenv("CURL_HSTS_HTTP")
#else
```

[↑ Back to docs](http_c_docs.md)

### `CURL_HTTP_VERSION_1_0`

```
    return FALSE;
  if((data->state.httpwant == CURL_HTTP_VERSION_1_0) &&
     (conn->httpversion <= 10))
```

[↑ Back to docs](http_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
      connclose(conn, "Force HTTP/1.1 connection");
      data->state.httpwant = CURL_HTTP_VERSION_1_1;
    }
```

[↑ Back to docs](http_c_docs.md)

### `CURL_HTTP_VERSION_2`

```
    break;
  case CURL_HTTP_VERSION_2:
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](http_c_docs.md)

### `CURL_HTTP_VERSION_3`

```

  if(data->state.httpwant == CURL_HTTP_VERSION_3ONLY) {
    CURLcode result = Curl_conn_may_http3(data, conn);
```

[↑ Back to docs](http_c_docs.md)

### `CURL_HTTP_VERSION_3ONLY`

```

  if(data->state.httpwant == CURL_HTTP_VERSION_3ONLY) {
    CURLcode result = Curl_conn_may_http3(data, conn);
```

[↑ Back to docs](http_c_docs.md)

### `CURL_HTTP_VERSION_NONE`

```
    return FALSE;
  return ((data->state.httpwant == CURL_HTTP_VERSION_NONE) ||
          (data->state.httpwant >= CURL_HTTP_VERSION_1_1));
```

[↑ Back to docs](http_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
        !strcmp(host, "::1") ? TRUE : FALSE;
      Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
      co = Curl_cookie_getli...
```

[↑ Back to docs](http_c_docs.md)

### `CURL_LOCK_DATA_COOKIE`

```
        !strcmp(host, "::1") ? TRUE : FALSE;
      Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
      co = Curl_cookie_getli...
```

[↑ Back to docs](http_c_docs.md)

### `CURL_OFFT_FLOW`

```
      }
      else if(offt == CURL_OFFT_FLOW) {
        /* out of range */
```

[↑ Back to docs](http_c_docs.md)

### `CURL_OFFT_OK`

```

      if(offt == CURL_OFFT_OK) {
        k->size = contentlength;
```

[↑ Back to docs](http_c_docs.md)

### `CURL_TIMECOND_IFMODSINCE`

```

  case CURL_TIMECOND_IFMODSINCE:
    condp = "If-Modified-Since";
```

[↑ Back to docs](http_c_docs.md)

### `CURL_TIMECOND_IFUNMODSINCE`

```
    break;
  case CURL_TIMECOND_IFUNMODSINCE:
    condp = "If-Unmodified-Since";
```

[↑ Back to docs](http_c_docs.md)

### `CURL_TIMECOND_LASTMOD`

```
    break;
  case CURL_TIMECOND_LASTMOD:
    condp = "Last-Modified";
```

[↑ Back to docs](http_c_docs.md)

### `CURL_TIMECOND_NONE`

```

  if(data->set.timecondition == CURL_TIMECOND_NONE)
    /* no condition was asked for */
```

[↑ Back to docs](http_c_docs.md)

### `CURL_XFER_SENDRECV`

```
    /* setup variables for the upcoming transfer */
    Curl_xfer_setup1(data, CURL_XFER_SENDRECV, -1, TRUE);
  }
```

[↑ Back to docs](http_c_docs.md)

### `CURLcode`

```
static bool http_exp100_is_waiting(struct Curl_easy *data);
static CURLcode http_exp100_add_reader(struct Curl_easy *data);
static void http_exp100_se...
```

[↑ Back to docs](http_c_docs.md)

### `CURLofft`

```
      curl_off_t contentlength;
      CURLofft offt = curlx_strtoofft(v, NULL, 10, &contentlength);

```

[↑ Back to docs](http_c_docs.md)

### `Called`

```
/*
 * Called after the first HTTP response line (the status line) has been
 * received and parsed.
```

[↑ Back to docs](http_c_docs.md)

### `Cannot`

```
    failf(data, "HTTP server does not seem to support "
          "byte ranges. Cannot resume.");
    return CURLE_RANGE_ERROR;
```

[↑ Back to docs](http_c_docs.md)

### `Caveat`

```
    /* analyze the response to find out what to do. */
    /* Caveat: we clear anything in the header brigade, because a
     * response might switch ...
```

[↑ Back to docs](http_c_docs.md)

### `Check`

```
 * The current request needs to be done again - maybe due to a follow
 * or authentication negotiation. Check if:
 * 1) a rewind of the data sent to t...
```

[↑ Back to docs](http_c_docs.md)

### `Checks`

```
  /*
   * Checks for special headers coming up.
   */
```

[↑ Back to docs](http_c_docs.md)

### `Chunky`

```
      else {
        failf(data, "Chunky upload is not supported by HTTP 1.0");
        return CURLE_UPLOAD_FAILED;
```

[↑ Back to docs](http_c_docs.md)

### `Clear`

```

  /* Clear multipass flag. If authentication is not done yet, then it will get
   * a chance to be set back to true when we output the next auth head...
```

[↑ Back to docs](http_c_docs.md)

### `Close`

```
      /* we abort the transfer before it is completed == we ruin the
         reuse ability. Close the connection */
      streamclose(conn, "Simulate...
```

[↑ Back to docs](http_c_docs.md)

### `Connection`

```
              /* when asking for Transfer-Encoding, do not pass on a custom
                 Connection: */
              hd_name_eq(name, namelen, ST...
```

[↑ Back to docs](http_c_docs.md)

### `Content`

```
              /* this header (extended by formdata.c) is sent later */
              hd_name_eq(name, namelen, STRCONST("Content-Type:")))
        ;
```

[↑ Back to docs](http_c_docs.md)

### `Convert`

```
  case HTTPREQ_POST_FORM:
    /* Convert the form structure into a mime structure, then keep
       the conversion */
```

[↑ Back to docs](http_c_docs.md)

### `Cookie`

```
      else if((hd_name_eq(name, namelen, STRCONST("Authorization:")) ||
               hd_name_eq(name, namelen, STRCONST("Cookie:"))) &&
            ...
```

[↑ Back to docs](http_c_docs.md)

### `Coordinated`

```
   * represented in Greenwich Mean Time (GMT), without exception. For the
   * purposes of HTTP, GMT is exactly equal to UTC (Coordinated Universal
  ...
```

[↑ Back to docs](http_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_c_docs.md)

### `Create`

```

    /* Create the (updated) Connection: header */
    data->state.aptr.te = aprintf("Connection: %s%sTE\r\n" TE_HEADER,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_HttpReq`

```
                      const char *request,
                      Curl_HttpReq httpreq,
                      const char *path,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_add_custom_headers`

```

CURLcode Curl_add_custom_headers(struct Curl_easy *data,
                                 bool is_connect,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_add_timecondition`

```
#ifndef CURL_DISABLE_PARSEDATE
CURLcode Curl_add_timecondition(struct Curl_easy *data,
#ifndef USE_HYPER
```

[↑ Back to docs](http_c_docs.md)

### `Curl_altsvc_parse`

```
                         (conn->httpversion == 20) ? ALPN_h2 : ALPN_h1;
      return Curl_altsvc_parse(data, data->asi, v, id, conn->host.name,
      ...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_auth_allowed_to_host`

```
     due to a location-follow */
  if(Curl_auth_allowed_to_host(data)
#ifndef CURL_DISABLE_NETRC
```

[↑ Back to docs](http_c_docs.md)

### `Curl_auth_is_digest_supported`

```
            infof(data, "Ignoring duplicate digest auth header.");
          else if(Curl_auth_is_digest_supported()) {
            CURLcode result;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_auth_is_ntlm_supported`

```
        if((authp->avail & CURLAUTH_NTLM) ||
           Curl_auth_is_ntlm_supported()) {
          *availp |= CURLAUTH_NTLM;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_auth_is_spnego_supported`

```
      if((authp->avail & CURLAUTH_NEGOTIATE) ||
         Curl_auth_is_spnego_supported()) {
        *availp |= CURLAUTH_NEGOTIATE;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_base64_encode`

```

  result = Curl_base64_encode(out, strlen(out), &authorization, &size);
  if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_build_unencoding_stack`

```
       */
      return Curl_build_unencoding_stack(data, v, FALSE);
    }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_bump_headersize`

```

CURLcode Curl_bump_headersize(struct Curl_easy *data,
                              size_t delta,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_checkProxyheaders`

```
 */
char *Curl_checkProxyheaders(struct Curl_easy *data,
                             const struct connectdata *conn,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_checkheaders`

```
      (!proxy && data->state.aptr.user &&
       !Curl_checkheaders(data, STRCONST("Authorization")))) {
      auth = "Basic";
```

[↑ Back to docs](http_c_docs.md)

### `Curl_client_write`

```

  result = Curl_client_write(data, writetype, hd, hdlen);
  if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_compareheader`

```
/*
 * Curl_compareheader()
 *
```

[↑ Back to docs](http_c_docs.md)

### `Curl_conn_connect`

```

  return Curl_conn_connect(data, FIRSTSOCKET, FALSE, done);
}
```

[↑ Back to docs](http_c_docs.md)

### `Curl_conn_get_socket`

```
  (void)conn;
  socks[0] = Curl_conn_get_socket(data, FIRSTSOCKET);
  return GETSOCK_WRITESOCK(0);
```

[↑ Back to docs](http_c_docs.md)

### `Curl_conn_is_http2`

```
    return "3";
  if(Curl_conn_is_http2(data, conn, FIRSTSOCKET))
    return "2";
```

[↑ Back to docs](http_c_docs.md)

### `Curl_conn_is_http3`

```
{
  if(Curl_conn_is_http3(data, conn, FIRSTSOCKET))
    return "3";
```

[↑ Back to docs](http_c_docs.md)

### `Curl_conn_may_http3`

```
  if(data->state.httpwant == CURL_HTTP_VERSION_3ONLY) {
    CURLcode result = Curl_conn_may_http3(data, conn);
    if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_connect`

```
 * Curl_http_connect() performs HTTP stuff to do at connect-time, called from
 * the generic Curl_connect().
 */
```

[↑ Back to docs](http_c_docs.md)

### `Curl_cookie_add`

```
                      CURL_LOCK_ACCESS_SINGLE);
      Curl_cookie_add(data, data->cookies, TRUE, FALSE, v, host,
                      data->state.up....
```

[↑ Back to docs](http_c_docs.md)

### `Curl_cookie_freelist`

```
      }
      Curl_cookie_freelist(store);
    }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_cookie_getlist`

```
      Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
      co = Curl_cookie_getlist(data, data->cookies, host, data->state.up....
```

[↑ Back to docs](http_c_docs.md)

### `Curl_copy_header_value`

```
 */
char *Curl_copy_header_value(const char *header)
{
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader`

```
  curl_off_t bytessent = data->req.writebytecount;
  curl_off_t expectsend = Curl_creader_total_length(data);
  curl_off_t upload_remain = (expectsend...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_add`

```
  if(!result)
    result = Curl_creader_add(data, reader);
  if(!result) {
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_client_length`

```
       operations (as there is one packet coming back from the web server) */
    curl_off_t client_len = Curl_creader_client_length(data);
    if(cli...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_create`

```

  result = Curl_creader_create(&reader, data, &cr_exp100,
                               CURL_CR_PROTOCOL);
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_def_close`

```
  cr_exp100_read,
  Curl_creader_def_close,
  Curl_creader_def_needs_rewind,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_def_init`

```
  "cr-exp100",
  Curl_creader_def_init,
  cr_exp100_read,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_def_is_paused`

```
  Curl_creader_def_unpause,
  Curl_creader_def_is_paused,
  cr_exp100_done,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_def_needs_rewind`

```
  Curl_creader_def_close,
  Curl_creader_def_needs_rewind,
  Curl_creader_def_total_length,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_def_resume_from`

```
  Curl_creader_def_total_length,
  Curl_creader_def_resume_from,
  Curl_creader_def_rewind,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_def_rewind`

```
  Curl_creader_def_resume_from,
  Curl_creader_def_rewind,
  Curl_creader_def_unpause,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_def_total_length`

```
  Curl_creader_def_needs_rewind,
  Curl_creader_def_total_length,
  Curl_creader_def_resume_from,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_def_unpause`

```
  Curl_creader_def_rewind,
  Curl_creader_def_unpause,
  Curl_creader_def_is_paused,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_free`

```
  if(result && reader)
    Curl_creader_free(data, reader);
  return result;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_get_by_type`

```
{
  struct Curl_creader *r = Curl_creader_get_by_type(data, &cr_exp100);
  if(r)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_needs_rewind`

```
  bool little_upload_remains = (upload_remain >= 0 && upload_remain < 2000);
  bool needs_rewind = Curl_creader_needs_rewind(data);
  /* By default, w...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_read`

```
    DEBUGF(infof(data, "cr_exp100_read, pass through"));
    return Curl_creader_read(data, reader->next, buf, blen, nread, eos);
  }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_resume_from`

```
      CURLcode result;
      result = Curl_creader_resume_from(data, data->state.resume_from);
      if(result) {
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_set_buf`

```
      if(postsize > 0)
        result = Curl_creader_set_buf(data, data->set.postfields,
                                      (size_t)postsize);
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_set_fread`

```
    else
      result = Curl_creader_set_fread(data, postsize);
    return result;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_set_mime`

```
      curl_mime_headers(data->state.mimepost, NULL, 0);
      result = Curl_creader_set_mime(data, data->state.mimepost);
      if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_set_null`

```
    {
      result = Curl_creader_set_null(data);
    }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_set_rewind`

```
    infof(data, "Need to rewind upload for next request");
    Curl_creader_set_rewind(data, TRUE);
  }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_total_length`

```
  curl_off_t bytessent = data->req.writebytecount;
  curl_off_t expectsend = Curl_creader_total_length(data);
  curl_off_t upload_remain = (expectsend...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_creader_will_rewind`

```
    if((!data->req.authneg) && !conn->bits.close &&
       !Curl_creader_will_rewind(data)) {
      /*
```

[↑ Back to docs](http_c_docs.md)

### `Curl_crtype`

```

static const struct Curl_crtype cr_exp100 = {
  "cr-exp100",
```

[↑ Back to docs](http_c_docs.md)

### `Curl_debug`

```
   */
  Curl_debug(data, CURLINFO_HEADER_IN, (char *)hd, hdlen);

```

[↑ Back to docs](http_c_docs.md)

### `Curl_dyn_add`

```
#else
            result = Curl_dyn_addf(req, "%s\r\n", compare);
#endif
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dyn_addf`

```
#else
            result = Curl_dyn_addf(req, "%s\r\n", compare);
#endif
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dyn_addn`

```
    if(client_len > EXPECT_100_THRESHOLD || client_len < 0) {
      result = Curl_dyn_addn(r, STRCONST("Expect: 100-continue\r\n"));
      if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dyn_free`

```
#ifndef USE_HYPER
                Curl_dyn_free(req);
#endif
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dyn_init`

```
  /* initialize a dynamic send-buffer */
  Curl_dyn_init(&req, DYN_HTTP_REQUEST);

```

[↑ Back to docs](http_c_docs.md)

### `Curl_dyn_len`

```
    result = http_on_response(data, Curl_dyn_ptr(&last_header),
                              Curl_dyn_len(&last_header),
                            ...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dyn_ptr`

```
    Curl_dyn_reset(&data->state.headerb);
    result = http_on_response(data, Curl_dyn_ptr(&last_header),
                              Curl_dyn_len(&...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dyn_reset`

```

  Curl_dyn_reset(&data->state.headerb);
  Curl_hyper_done(data);
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dynhds_add`

```

CURLcode Curl_dynhds_add_custom(struct Curl_easy *data,
                                bool is_connect,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dynhds_add_custom`

```

CURLcode Curl_dynhds_add_custom(struct Curl_easy *data,
                                bool is_connect,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dynhds_count`

```
  }
  for(i = 0; !result && i < Curl_dynhds_count(&req->headers); ++i) {
    e = Curl_dynhds_getn(&req->headers, i);
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dynhds_free`

```
    free(req->path);
    Curl_dynhds_free(&req->headers);
    Curl_dynhds_free(&req->trailers);
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dynhds_get`

```
  else {
    e = Curl_dynhds_get(&req->headers, STRCONST("Host"));
    if(e)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dynhds_getn`

```
  for(i = 0; !result && i < Curl_dynhds_count(&req->headers); ++i) {
    e = Curl_dynhds_getn(&req->headers, i);
    if(!h2_non_field(e->name, e->name...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dynhds_init`

```
  }
  Curl_dynhds_init(&req->headers, 0, DYN_HTTP_REQUEST);
  Curl_dynhds_init(&req->trailers, 0, DYN_HTTP_REQUEST);
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dynhds_reset`

```

  Curl_dynhds_reset(h2_headers);
  Curl_dynhds_set_opts(h2_headers, DYNHDS_OPT_LOWERCASE);
```

[↑ Back to docs](http_c_docs.md)

### `Curl_dynhds_set_opts`

```
  Curl_dynhds_reset(h2_headers);
  Curl_dynhds_set_opts(h2_headers, DYNHDS_OPT_LOWERCASE);
  result = Curl_dynhds_add(h2_headers, STRCONST(HTTP_PSEUDO...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_easy`

```

static bool http_should_fail(struct Curl_easy *data, int httpcode);
static bool http_exp100_is_waiting(struct Curl_easy *data);
```

[↑ Back to docs](http_c_docs.md)

### `Curl_expire`

```
    data->req.keepon &= ~KEEP_SEND_TIMED;
    Curl_expire_done(data, EXPIRE_100_TIMEOUT);
  }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_expire_done`

```
    data->req.keepon &= ~KEEP_SEND_TIMED;
    Curl_expire_done(data, EXPIRE_100_TIMEOUT);
  }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_getdate_capped`

```
    if(v) {
      k->timeofdoc = Curl_getdate_capped(v);
      if(data->set.get_filetime)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_getformdata`

```
      Curl_mime_cleanpart(data->state.formp);
      result = Curl_getformdata(data, data->state.formp, data->set.httppost,
                           ...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_gmtime`

```

  result = Curl_gmtime(data->set.timevalue, &keeptime);
  if(result) {
```

[↑ Back to docs](http_c_docs.md)

### `Curl_handler`

```
 */
const struct Curl_handler Curl_handler_http = {
  "http",                               /* scheme */
```

[↑ Back to docs](http_c_docs.md)

### `Curl_handler_http`

```
 */
const struct Curl_handler Curl_handler_http = {
  "http",                               /* scheme */
```

[↑ Back to docs](http_c_docs.md)

### `Curl_handler_https`

```
 */
const struct Curl_handler Curl_handler_https = {
  "https",                              /* scheme */
```

[↑ Back to docs](http_c_docs.md)

### `Curl_headers_init`

```
   * or multiplex needs it here as well. */
  result = Curl_headers_init(data);
  if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_headersep`

```
    if(strncasecompare(head->data, thisheader, thislen) &&
       Curl_headersep(head->data[thislen]))
      return head->data;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_hsts_parse`

```
      CURLcode check =
        Curl_hsts_parse(data->hsts, conn->host.name, v);
      if(check)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http`

```
  "http",                               /* scheme */
  Curl_http_setup_conn,                 /* setup_connection */
  Curl_http,                      ...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http2_may_switch`

```
    /* Check if user wants to use HTTP/2 with clear TCP */
    if(Curl_http2_may_switch(data, conn, FIRSTSOCKET)) {
      DEBUGF(infof(data, "HTTP/2 o...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http2_request_upgrade`

```
       over SSL */
    result = Curl_http2_request_upgrade(&req, data);
    if(result) {
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http2_switch`

```
      ) {
      result = Curl_http2_switch(data, conn, FIRSTSOCKET);
      if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http2_upgrade`

```
         * be processed. */
        result = Curl_http2_upgrade(data, conn, FIRSTSOCKET, buf, blen);
        if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_auth_act`

```
/*
 * Curl_http_auth_act() gets called when all HTTP headers have been received
 * and it checks what authentication methods that are available and de...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_connect`

```
  ZERO_NULL,                            /* do_more */
  Curl_http_connect,                    /* connect_it */
  ZERO_NULL,                           ...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_cookies`

```

CURLcode Curl_http_cookies(struct Curl_easy *data,
                           struct connectdata *conn,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_decode_status`

```
/* Decode HTTP status code string. */
CURLcode Curl_http_decode_status(int *pstatus, const char *s, size_t len)
{
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_done`

```
  Curl_http,                            /* do_it */
  Curl_http_done,                       /* done */
  ZERO_NULL,                            /* do_m...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_exp100_got100`

```
       */
      Curl_http_exp100_got100(data);
      break;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_exp100_is_selected`

```
        if(!Curl_req_done_sending(data)) {
          if((k->httpcode == 417) && Curl_http_exp100_is_selected(data)) {
            /* 417 Expectation F...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_firstwrite`

```

CURLcode Curl_http_firstwrite(struct Curl_easy *data)
{
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_getsock_do`

```
  ZERO_NULL,                            /* proto_getsock */
  Curl_http_getsock_do,                 /* doing_getsock */
  ZERO_NULL,                  ...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_header`

```
/*
 * Curl_http_header() parses a single response header.
 */
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_host`

```

CURLcode Curl_http_host(struct Curl_easy *data, struct connectdata *conn)
{
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_input_auth`

```
/*
 * Curl_http_input_auth() deals with Proxy-Authenticate: and WWW-Authenticate:
 * headers. They are dealt with both in the transfer.c main loop and...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_method`

```

void Curl_http_method(struct Curl_easy *data, struct connectdata *conn,
                      const char **method, Curl_HttpReq *reqp)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_output_auth`

```
/**
 * Curl_http_output_auth() setups the authentication headers for the
 * host/proxy and the correct authentication
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_range`

```

CURLcode Curl_http_range(struct Curl_easy *data,
                         Curl_HttpReq httpreq)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_req_complete`

```

CURLcode Curl_http_req_complete(struct Curl_easy *data,
                                struct dynbuf *r, Curl_HttpReq httpreq)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_req_free`

```
  if(result && req)
    Curl_http_req_free(req);
  *preq = result? NULL : req;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_req_make`

```

CURLcode Curl_http_req_make(struct httpreq **preq,
                            const char *method, size_t m_len,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_req_make2`

```

CURLcode Curl_http_req_make2(struct httpreq **preq,
                             const char *method, size_t m_len,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_req_set_reader`

```

CURLcode Curl_http_req_set_reader(struct Curl_easy *data,
                                  Curl_HttpReq httpreq,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_req_to_h2`

```

CURLcode Curl_http_req_to_h2(struct dynhds *h2_headers,
                             struct httpreq *req, struct Curl_easy *data)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_resp_free`

```
  if(result && resp)
    Curl_http_resp_free(resp);
  *presp = result? NULL : resp;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_resp_make`

```

CURLcode Curl_http_resp_make(struct http_resp **presp,
                             int status,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_setup_conn`

```
  "http",                               /* scheme */
  Curl_http_setup_conn,                 /* setup_connection */
  Curl_http,                      ...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_size`

```
   retrieved by the user in the final call. */
CURLcode Curl_http_size(struct Curl_easy *data)
{
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_statusline`

```
 */
CURLcode Curl_http_statusline(struct Curl_easy *data,
                              struct connectdata *conn)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_target`

```
 */
CURLcode Curl_http_target(struct Curl_easy *data,
                          struct connectdata *conn,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_useragent`

```

CURLcode Curl_http_useragent(struct Curl_easy *data)
{
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_write_resp`

```
  ZERO_NULL,                            /* disconnect */
  Curl_http_write_resp,                 /* write_resp */
  Curl_http_write_resp_hd,          ...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_write_resp_hd`

```
  Curl_http_write_resp,                 /* write_resp */
  Curl_http_write_resp_hd,              /* write_resp_hd */
  ZERO_NULL,                     ...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_http_write_resp_hds`

```
 */
CURLcode Curl_http_write_resp_hds(struct Curl_easy *data,
                                  const char *buf, size_t blen,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_httpchunk_add_reader`

```
  if(data->req.upload_chunky) {
    result = Curl_httpchunk_add_reader(data);
    if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_hyper_done`

```
  Curl_dyn_reset(&data->state.headerb);
  Curl_hyper_done(data);

```

[↑ Back to docs](http_c_docs.md)

### `Curl_hyper_header`

```
#ifdef USE_HYPER
            result = Curl_hyper_header(data, req, compare);
#else
```

[↑ Back to docs](http_c_docs.md)

### `Curl_input_digest`

```
             * Digest */
            result = Curl_input_digest(data, proxy, auth);
            if(result) {
```

[↑ Back to docs](http_c_docs.md)

### `Curl_input_negotiate`

```
        if(authp->picked == CURLAUTH_NEGOTIATE) {
          CURLcode result = Curl_input_negotiate(data, conn, proxy, auth);
          if(!result) {
```

[↑ Back to docs](http_c_docs.md)

### `Curl_input_ntlm`

```
            /* NTLM authentication is picked and activated */
            CURLcode result = Curl_input_ntlm(data, proxy, auth);
            if(!result...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_meets_timecondition`

```

    if(!Curl_meets_timecondition(data, k->timeofdoc)) {
      k->done = TRUE;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_memdup0`

```

  return Curl_memdup0(start, len);
}
```

[↑ Back to docs](http_c_docs.md)

### `Curl_mime_cleanpart`

```
        return CURLE_OUT_OF_MEMORY;
      Curl_mime_cleanpart(data->state.formp);
      result = Curl_getformdata(data, data->state.formp, data->set.h...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_mime_prepare_headers`

```
      curl_mime_headers(data->state.mimepost, data->set.headers, 0);
      result = Curl_mime_prepare_headers(data, data->state.mimepost, cthdr,
     ...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_month`

```
            tm->tm_mday,
            Curl_month[tm->tm_mon],
            tm->tm_year + 1900,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_multi_connchanged`

```
       allow a pending pipewait to continue */
    Curl_multi_connchanged(data->multi);
  }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_now`

```
    ctx->state = EXP100_AWAITING_CONTINUE;
    ctx->start = Curl_now();
    Curl_expire(data, data->set.expect_100_timeout, EXPIRE_100_TIMEOUT);
```

[↑ Back to docs](http_c_docs.md)

### `Curl_output_aws_sigv4`

```
    auth = "AWS_SIGV4";
    result = Curl_output_aws_sigv4(data, proxy);
    if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_output_digest`

```
    auth = "Digest";
    result = Curl_output_digest(data,
                                proxy,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_output_negotiate`

```
    auth = "Negotiate";
    result = Curl_output_negotiate(data, conn, proxy);
    if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_output_ntlm`

```
    auth = "NTLM";
    result = Curl_output_ntlm(data, proxy);
    if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_pgrsSetDownloadSize`

```
    }
    Curl_pgrsSetDownloadSize(data, k->size);
    k->maxdownload = k->size;
```

[↑ Back to docs](http_c_docs.md)

### `Curl_pgrsSetUploadSize`

```
  if(!result) {
    Curl_pgrsSetUploadSize(data, req_clen);
    if(announced_exp100)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_raw_toupper`

```
        if(type && type[6] && type[7] == 0) {
          switch(Curl_raw_toupper(type[6])) {
          case 'A':
```

[↑ Back to docs](http_c_docs.md)

### `Curl_req_abort_sending`

```
            data->req.newurl = strdup(data->state.url);
            Curl_req_abort_sending(data);
          }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_req_done_sending`

```
         */
        if(!Curl_req_done_sending(data)) {
          if((k->httpcode == 417) && Curl_http_exp100_is_selected(data)) {
```

[↑ Back to docs](http_c_docs.md)

### `Curl_req_send`

```
    if(!result)
      result = Curl_req_send(data, &req);
  }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_rtsp_parseheader`

```
  if(conn->handler->protocol & CURLPROTO_RTSP) {
    result = Curl_rtsp_parseheader(data, hd);
    if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_safefree`

```
       out in bug #2284386 */
    Curl_safefree(data->req.newurl);
    data->req.newurl = strdup(data->state.url); /* clone URL */
```

[↑ Back to docs](http_c_docs.md)

### `Curl_share_lock`

```
        !strcmp(host, "::1") ? TRUE : FALSE;
      Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
      co = Curl_cookie_getli...
```

[↑ Back to docs](http_c_docs.md)

### `Curl_share_unlock`

```
                               secure_context);
      Curl_share_unlock(data, CURL_LOCK_DATA_COOKIE);
    }
```

[↑ Back to docs](http_c_docs.md)

### `Curl_timediff`

```
  case EXP100_AWAITING_CONTINUE:
    ms = Curl_timediff(Curl_now(), ctx->start);
    if(ms < data->set.expect_100_timeout) {
```

[↑ Back to docs](http_c_docs.md)

### `Curl_transferencode`

```
#ifdef HAVE_LIBZ
CURLcode Curl_transferencode(struct Curl_easy *data)
{
```

[↑ Back to docs](http_c_docs.md)

### `Curl_use_http_1_1plus`

```
 */
bool Curl_use_http_1_1plus(const struct Curl_easy *data,
                           const struct connectdata *conn)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_wkday`

```
            condp,
            Curl_wkday[tm->tm_wday?tm->tm_wday-1:6],
            tm->tm_mday,
```

[↑ Back to docs](http_c_docs.md)

### `Curl_ws_accept`

```
         * WebSockets format and taken in by the protocol handler. */
        result = Curl_ws_accept(data, buf, blen);
        if(result)
```

[↑ Back to docs](http_c_docs.md)

### `Curl_ws_request`

```
  if(!result && conn->handler->protocol&(CURLPROTO_WS|CURLPROTO_WSS))
    result = Curl_ws_request(data, &req);
#endif
```

[↑ Back to docs](http_c_docs.md)

### `Curl_xfer_setup1`

```
    /* setup variables for the upcoming transfer */
    Curl_xfer_setup1(data, CURL_XFER_SENDRECV, -1, TRUE);
  }
```

[↑ Back to docs](http_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(data);

```

[↑ Back to docs](http_c_docs.md)

### `DEBUGBUILD`

```
         ((data->conn->handler->flags & PROTOPT_SSL) ||
#ifdef DEBUGBUILD
          /* allow debug builds to circumvent the HTTPS restriction */
```

[↑ Back to docs](http_c_docs.md)

### `DEBUGF`

```
  default:
    DEBUGF(infof(data, "invalid time condition"));
    return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](http_c_docs.md)

### `DOING`

```

/* this returns the socket to wait for in the DO and DOING state for the multi
   interface and then we are always _sending_ a request and thus we wa...
```

[↑ Back to docs](http_c_docs.md)

### `DONE`

```

  if(!premature && /* this check is pointless when DONE is called before the
                      entire operation is complete */
```

[↑ Back to docs](http_c_docs.md)

### `DYNHDS_OPT_LOWERCASE`

```
  Curl_dynhds_reset(h2_headers);
  Curl_dynhds_set_opts(h2_headers, DYNHDS_OPT_LOWERCASE);
  result = Curl_dynhds_add(h2_headers, STRCONST(HTTP_PSEUDO...
```

[↑ Back to docs](http_c_docs.md)

### `DYN_HTTP_REQUEST`

```
  /* initialize a dynamic send-buffer */
  Curl_dyn_init(&req, DYN_HTTP_REQUEST);

```

[↑ Back to docs](http_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](http_c_docs.md)

### `Decode`

```

/* Decode HTTP status code string. */
CURLcode Curl_http_decode_status(int *pstatus, const char *s, size_t len)
```

[↑ Back to docs](http_c_docs.md)

### `Default`

```
       * tells us the connection will be kept alive for our
       * pleasure. Default action for 1.0 is to close.
       *
```

[↑ Back to docs](http_c_docs.md)

### `Determine`

```
/*
 * Determine if we should use HTTP 1.1 (OR BETTER) for this request. Reasons
 * to avoid it include:
```

[↑ Back to docs](http_c_docs.md)

### `Digest`

```
  if(authstatus->picked == CURLAUTH_DIGEST) {
    auth = "Digest";
    result = Curl_output_digest(data,
```

[↑ Back to docs](http_c_docs.md)

### `Done`

```
    http_exp100_continue(data, reader);
    infof(data, "Done waiting for 100-continue");
    FALLTHROUGH();
```

[↑ Back to docs](http_c_docs.md)


## E

### `EXP100_AWAITING_CONTINUE`

```
    DEBUGF(infof(data, "cr_exp100_read, start AWAITING_CONTINUE"));
    ctx->state = EXP100_AWAITING_CONTINUE;
    ctx->start = Curl_now();
```

[↑ Back to docs](http_c_docs.md)

### `EXP100_FAILED`

```
    return CURLE_OK;
  case EXP100_FAILED:
    DEBUGF(infof(data, "cr_exp100_read, expectation failed, error"));
```

[↑ Back to docs](http_c_docs.md)

### `EXP100_SENDING_REQUEST`

```
  switch(ctx->state) {
  case EXP100_SENDING_REQUEST:
    /* We are now waiting for a reply from the server or
```

[↑ Back to docs](http_c_docs.md)

### `EXP100_SEND_DATA`

```
  struct cr_exp100_ctx *ctx = reader->ctx;
  if(ctx->state > EXP100_SEND_DATA) {
    ctx->state = EXP100_SEND_DATA;
```

[↑ Back to docs](http_c_docs.md)

### `EXPECT_100_THRESHOLD`

```
    curl_off_t client_len = Curl_creader_client_length(data);
    if(client_len > EXPECT_100_THRESHOLD || client_len < 0) {
      result = Curl_dyn_ad...
```

[↑ Back to docs](http_c_docs.md)

### `EXPIRE_100_TIMEOUT`

```
    data->req.keepon &= ~KEEP_SEND_TIMED;
    Curl_expire_done(data, EXPIRE_100_TIMEOUT);
  }
```

[↑ Back to docs](http_c_docs.md)

### `Each`

```
{
  /* RFC2616, section 4.2 says: "Each header field consists of a name followed
   * by a colon (":") and the field value. Field names are case-insen...
```

[↑ Back to docs](http_c_docs.md)

### `Either`

```
  /*
  ** Either we are not authenticating, or we are supposed to be authenticating
  ** something else. This is an error.
```

[↑ Back to docs](http_c_docs.md)

### `Empty`

```
              /*
               * Empty block to terminate the if-else chain correctly.
               *
```

[↑ Back to docs](http_c_docs.md)

### `Encoding`

```
      else if(data->state.aptr.te &&
              /* when asking for Transfer-Encoding, do not pass on a custom
                 Connection: */
```

[↑ Back to docs](http_c_docs.md)

### `Examine`

```
  /*
  ** Examine the current authentication state to see if this is an error. The
  ** idea is for this function to get called after processing all t...
```

[↑ Back to docs](http_c_docs.md)

### `Except`

```
       custom Host: header if this is NOT a redirect, as setting Host: in the
       redirected request is being out on thin ice. Except if the hostna...
```

[↑ Back to docs](http_c_docs.md)

### `Expect`

```
  *announced_exp100 = FALSE;
  /* Avoid Expect: 100-continue if Upgrade: is used */
  if(data->req.upgr101 != UPGR101_INIT)
```

[↑ Back to docs](http_c_docs.md)

### `Expectation`

```
       * General treatment of errors when about to send data. Including :
       * "417 Expectation Failed", while waiting for 100-continue.
       *
```

[↑ Back to docs](http_c_docs.md)

### `Extract`

```
    }
    /* Extract the URL to use in the request. */
    uc = curl_url_get(h, CURLUPART_URL, &url, CURLU_NO_DEFAULT_PORT);
```

[↑ Back to docs](http_c_docs.md)


## F

### `FALLTHROUGH`

```
      data->info.timecond = TRUE;
    FALLTHROUGH();
  case 204:
```

[↑ Back to docs](http_c_docs.md)

### `FALSE`

```
    pick->picked = CURLAUTH_PICKNONE; /* we select to use nothing */
    picked = FALSE;
  }
```

[↑ Back to docs](http_c_docs.md)

### `FIRSTSOCKET`

```

  return Curl_conn_connect(data, FIRSTSOCKET, FALSE, done);
}
```

[↑ Back to docs](http_c_docs.md)

### `FIXME`

```
    streamclose(conn, "Mid-auth HTTP and much data left to send");
    /* FIXME: questionable manipulation here, can we do this differently? */
    da...
```

[↑ Back to docs](http_c_docs.md)

### `FULL`

```
    /****
     * We now have a FULL header line in 'headerb'.
     *****/
```

[↑ Back to docs](http_c_docs.md)

### `Failed`

```
       * General treatment of errors when about to send data. Including :
       * "417 Expectation Failed", while waiting for 100-continue.
       *
```

[↑ Back to docs](http_c_docs.md)

### `Field`

```
  /* RFC2616, section 4.2 says: "Each header field consists of a name followed
   * by a colon (":") and the field value. Field names are case-insensi...
```

[↑ Back to docs](http_c_docs.md)

### `Find`

```

  /* Find the end of the header name */
  while(*header && (*header != ':'))
```

[↑ Back to docs](http_c_docs.md)

### `For`

```
/*
 * Forward declarations.
 */
```

[↑ Back to docs](http_c_docs.md)

### `Force`

```
      infof(data, "Forcing HTTP/1.1 for NTLM");
      connclose(conn, "Force HTTP/1.1 connection");
      data->state.httpwant = CURL_HTTP_VERSION_1_1...
```

[↑ Back to docs](http_c_docs.md)

### `Forcing`

```
       conn->httpversion > 11) {
      infof(data, "Forcing HTTP/1.1 for NTLM");
      connclose(conn, "Force HTTP/1.1 connection");
```

[↑ Back to docs](http_c_docs.md)

### `Forward`

```
/*
 * Forward declarations.
 */
```

[↑ Back to docs](http_c_docs.md)

### `Free`

```
  if(!data->state.this_is_a_follow) {
    /* Free to avoid leaking memory on multiple requests */
    free(data->state.first_host);
```

[↑ Back to docs](http_c_docs.md)


## G

### `GET`

```
       no authentication seems to be required and
       we did not try HEAD or GET */
    if((data->state.httpreq != HTTPREQ_GET) &&
```

[↑ Back to docs](http_c_docs.md)

### `GETSOCK_WRITESOCK`

```
  socks[0] = Curl_conn_get_socket(data, FIRSTSOCKET);
  return GETSOCK_WRITESOCK(0);
}
```

[↑ Back to docs](http_c_docs.md)

### `GMT`

```
  /* The If-Modified-Since header family should have their times set in
   * GMT as RFC2616 defines: "All HTTP date/time stamps MUST be
   * represent...
```

[↑ Back to docs](http_c_docs.md)

### `GSS`

```
      ongoing_auth = "NEGOTIATE";
      if((conn->http_negotiate_state != GSS_AUTHNONE) ||
         (conn->proxy_negotiate_state != GSS_AUTHNONE)) {
```

[↑ Back to docs](http_c_docs.md)

### `GSS_AUTHDONE`

```
  }
  if((conn->http_negotiate_state == GSS_AUTHDONE) &&
     (data->req.httpcode != 401)) {
```

[↑ Back to docs](http_c_docs.md)

### `GSS_AUTHNONE`

```
      ongoing_auth = "NEGOTIATE";
      if((conn->http_negotiate_state != GSS_AUTHNONE) ||
         (conn->proxy_negotiate_state != GSS_AUTHNONE)) {
```

[↑ Back to docs](http_c_docs.md)

### `GSS_AUTHRECV`

```
            /* we received a GSS auth token and we dealt with it fine */
            *negstate = GSS_AUTHRECV;
          }
```

[↑ Back to docs](http_c_docs.md)

### `GSS_AUTHSUCC`

```
     (data->req.httpcode != 401)) {
    conn->http_negotiate_state = GSS_AUTHSUCC;
  }
```

[↑ Back to docs](http_c_docs.md)

### `General`

```
      /*
       * General treatment of errors when about to send data. Including :
       * "417 Expectation Failed", while waiting for 100-continue.
```

[↑ Back to docs](http_c_docs.md)

### `Get`

```

  /* Get the request body length that has been set up */
  req_clen = Curl_creader_total_length(data);
```

[↑ Back to docs](http_c_docs.md)

### `Got`

```
            if(!k->writebytecount && http_exp100_is_waiting(data)) {
              infof(data, "Got HTTP failure 417 while waiting for a 100");
      ...
```

[↑ Back to docs](http_c_docs.md)

### `Greenwich`

```
   * GMT as RFC2616 defines: "All HTTP date/time stamps MUST be
   * represented in Greenwich Mean Time (GMT), without exception. For the
   * purpose...
```

[↑ Back to docs](http_c_docs.md)


## H

### `H2_NON_FIELD`

```

static struct name_const H2_NON_FIELD[] = {
  { STRCONST("Host") },
```

[↑ Back to docs](http_c_docs.md)

### `HAVE_ARPA_INET_H`

```
#endif
#ifdef HAVE_ARPA_INET_H
#include <arpa/inet.h>
```

[↑ Back to docs](http_c_docs.md)

### `HAVE_LIBZ`

```

#ifdef HAVE_LIBZ
CURLcode Curl_transferencode(struct Curl_easy *data)
```

[↑ Back to docs](http_c_docs.md)

### `HAVE_NETDB_H`

```

#ifdef HAVE_NETDB_H
#include <netdb.h>
```

[↑ Back to docs](http_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#include <netinet/in.h>
```

[↑ Back to docs](http_c_docs.md)

### `HAVE_NET_IF_H`

```
#endif
#ifdef HAVE_NET_IF_H
#include <net/if.h>
```

[↑ Back to docs](http_c_docs.md)

### `HAVE_SYS_IOCTL_H`

```
#endif
#ifdef HAVE_SYS_IOCTL_H
#include <sys/ioctl.h>
```

[↑ Back to docs](http_c_docs.md)

### `HAVE_SYS_PARAM_H`

```

#ifdef HAVE_SYS_PARAM_H
#include <sys/param.h>
```

[↑ Back to docs](http_c_docs.md)

### `HD_IS`

```
/* HTTP header has field name `n` (a string constant) */
#define HD_IS(hd, hdlen, n) \
  (((hdlen) >= (sizeof(n)-1)) && curl_strnequal((n), (hd), (siz...
```

[↑ Back to docs](http_c_docs.md)

### `HD_IS_AND_SAYS`

```
 * (a string constant) in its value(s) */
#define HD_IS_AND_SAYS(hd, hdlen, n, v) \
  (HD_IS(hd, hdlen, n) && \
```

[↑ Back to docs](http_c_docs.md)

### `HD_VAL`

```

#define HD_VAL(hd, hdlen, n) \
  ((((hdlen) >= (sizeof(n)-1)) && \
```

[↑ Back to docs](http_c_docs.md)

### `HEAD`

```
       no authentication seems to be required and
       we did not try HEAD or GET */
    if((data->state.httpreq != HTTPREQ_GET) &&
```

[↑ Back to docs](http_c_docs.md)

### `HEADER_CONNECT`

```
  HEADER_PROXY,   /* regular request to proxy */
  HEADER_CONNECT  /* sending CONNECT to a proxy */
};
```

[↑ Back to docs](http_c_docs.md)

### `HEADER_PROXY`

```
  HEADER_SERVER,  /* direct to server */
  HEADER_PROXY,   /* regular request to proxy */
  HEADER_CONNECT  /* sending CONNECT to a proxy */
```

[↑ Back to docs](http_c_docs.md)

### `HEADER_SERVER`

```
enum proxy_use {
  HEADER_SERVER,  /* direct to server */
  HEADER_PROXY,   /* regular request to proxy */
```

[↑ Back to docs](http_c_docs.md)

### `HTTP`

```

#ifndef CURL_DISABLE_HTTP

```

[↑ Back to docs](http_c_docs.md)

### `HTTP2`

```
     (data->state.httpwant == CURL_HTTP_VERSION_2)) {
    /* append HTTP2 upgrade magic stuff to the HTTP request if it is not done
       over SSL */
```

[↑ Back to docs](http_c_docs.md)

### `HTTP200ALIASES`

```
      if(!fine_statusline) {
        /* If user has set option HTTP200ALIASES,
           compare header line against list of aliases
```

[↑ Back to docs](http_c_docs.md)

### `HTTPREQ_GET`

```
       we did not try HEAD or GET */
    if((data->state.httpreq != HTTPREQ_GET) &&
       (data->state.httpreq != HTTPREQ_HEAD)) {
```

[↑ Back to docs](http_c_docs.md)

### `HTTPREQ_HEAD`

```
    if((data->state.httpreq != HTTPREQ_GET) &&
       (data->state.httpreq != HTTPREQ_HEAD)) {
      data->req.newurl = strdup(data->state.url); /* cl...
```

[↑ Back to docs](http_c_docs.md)

### `HTTPREQ_POST`

```
        ;
      else if(data->state.httpreq == HTTPREQ_POST_FORM &&
              /* this header (extended by formdata.c) is sent later */
```

[↑ Back to docs](http_c_docs.md)

### `HTTPREQ_POST_FORM`

```
        ;
      else if(data->state.httpreq == HTTPREQ_POST_FORM &&
              /* this header (extended by formdata.c) is sent later */
```

[↑ Back to docs](http_c_docs.md)

### `HTTPREQ_POST_MIME`

```
        ;
      else if(data->state.httpreq == HTTPREQ_POST_MIME &&
              /* this header is sent later */
```

[↑ Back to docs](http_c_docs.md)

### `HTTPREQ_PUT`

```
     data->state.upload)
    httpreq = HTTPREQ_PUT;

```

[↑ Back to docs](http_c_docs.md)

### `HTTPS`

```
/*
 * HTTPS handler interface.
 */
```

[↑ Back to docs](http_c_docs.md)

### `HTTP_PSEUDO_AUTHORITY`

```
  if(!result && authority) {
    result = Curl_dynhds_add(h2_headers, STRCONST(HTTP_PSEUDO_AUTHORITY),
                             authority, strlen(...
```

[↑ Back to docs](http_c_docs.md)

### `HTTP_PSEUDO_METHOD`

```
  Curl_dynhds_set_opts(h2_headers, DYNHDS_OPT_LOWERCASE);
  result = Curl_dynhds_add(h2_headers, STRCONST(HTTP_PSEUDO_METHOD),
                       ...
```

[↑ Back to docs](http_c_docs.md)

### `HTTP_PSEUDO_PATH`

```
  if(!result && req->path) {
    result = Curl_dynhds_add(h2_headers, STRCONST(HTTP_PSEUDO_PATH),
                             req->path, strlen(req->...
```

[↑ Back to docs](http_c_docs.md)

### `HTTP_PSEUDO_SCHEME`

```
  else if(strcmp("CONNECT", req->method)) {
    scheme = Curl_checkheaders(data, STRCONST(HTTP_PSEUDO_SCHEME));
    if(scheme) {
```

[↑ Back to docs](http_c_docs.md)

### `Header`

```
/*
 * checkProxyHeaders() checks the linked list of custom proxy headers
 * if proxy headers are not available, then it will lookup into http header
```

[↑ Back to docs](http_c_docs.md)

### `Here`

```
  /*
   * Here we check if we want the specific single authentication (using ==) and
   * if we do, we initiate usage of it.
```

[↑ Back to docs](http_c_docs.md)

### `Host`

```
      if(data->state.aptr.host &&
         /* a Host: header was sent already, do not pass on any custom Host:
            header as that will produce...
```

[↑ Back to docs](http_c_docs.md)

### `However`

```
       * x-compress are the same as gzip and compress. (Sec 3.5 RFC
       * 2616). zlib cannot handle compress. However, errors are
       * handled ...
```

[↑ Back to docs](http_c_docs.md)


## I

### `IDN`

```
    /* The path sent to the proxy is in fact the entire URL. But if the remote
       host is a IDN-name, we must make sure that the request we produc...
```

[↑ Back to docs](http_c_docs.md)

### `IPv6`

```
    /* When building Host: headers, we must put the hostname within
       [brackets] if the hostname is a plain IPv6-address. RFC2732-style. */
    c...
```

[↑ Back to docs](http_c_docs.md)

### `ISBLANK`

```

      while(*p && ISBLANK(*p))
        p++;
```

[↑ Back to docs](http_c_docs.md)

### `ISDIGIT`

```
      /* Move forward until first digit or asterisk */
      while(*ptr && !ISDIGIT(*ptr) && *ptr != '*')
        ptr++;
```

[↑ Back to docs](http_c_docs.md)

### `ISSPACE`

```
  start = header;
  while(*start && ISSPACE(*start))
    start++;
```

[↑ Back to docs](http_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_c_docs.md)

### `Ignoring`

```
            else {
              infof(data, "Authentication problem. Ignoring this.");
              data->state.authproblem = TRUE;
```

[↑ Back to docs](http_c_docs.md)

### `Illegal`

```
      if(check)
        infof(data, "Illegal STS header skipped");
#ifdef DEBUGBUILD
```

[↑ Back to docs](http_c_docs.md)

### `Including`

```
      /*
       * General treatment of errors when about to send data. Including :
       * "417 Expectation Failed", while waiting for 100-continue.
```

[↑ Back to docs](http_c_docs.md)

### `Intermediate`

```
  if(k->httpcode < 200 && last_hd) {
    /* Intermediate responses might trigger processing of more
     * responses, write the last header to the cli...
```

[↑ Back to docs](http_c_docs.md)

### `Invalid`

```
  if(result) {
    failf(data, "Invalid TIMEVALUE");
    return result;
```

[↑ Back to docs](http_c_docs.md)


## J

### `JavaWebServer`

```
         The second format was added since Sun's webserver
         JavaWebServer/1.1.1 obviously sends the header this way!
         The third added ...
```

[↑ Back to docs](http_c_docs.md)

### `Just`

```
  /* For really small puts we do not use Expect: headers at all, and for
     the somewhat bigger ones we allow the app to disable it. Just make
     ...
```

[↑ Back to docs](http_c_docs.md)


## K

### `KEEP_RECV`

```
         and we are set to close anyway. */
      k->keepon &= ~KEEP_RECV;
      k->done = TRUE;
```

[↑ Back to docs](http_c_docs.md)

### `KEEP_SEND`

```
      infof(data, "Keep sending data to get tossed away");
      k->keepon |= KEEP_SEND;
    }
```

[↑ Back to docs](http_c_docs.md)

### `KEEP_SEND_TIMED`

```
    data->req.keepon |= KEEP_SEND;
    data->req.keepon &= ~KEEP_SEND_TIMED;
    Curl_expire_done(data, EXPIRE_100_TIMEOUT);
```

[↑ Back to docs](http_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](http_c_docs.md)

### `Keep`

```
                                           STRCONST("Proxy-Connection")))?
                  "Proxy-Connection: Keep-Alive\r\n":"",
#else
```

[↑ Back to docs](http_c_docs.md)


## L

### `LWS`

```
   * by a colon (":") and the field value. Field names are case-insensitive.
   * The field value MAY be preceded by any amount of LWS, though a singl...
```

[↑ Back to docs](http_c_docs.md)

### `Last`

```
  case CURL_TIMECOND_LASTMOD:
    condp = "Last-Modified";
    len = 13;
```

[↑ Back to docs](http_c_docs.md)

### `Length`

```
                 we will force length zero then */
              hd_name_eq(name, namelen, STRCONST("Content-Length:")))
        ;
```

[↑ Back to docs](http_c_docs.md)

### `Let`

```
  switch(httpreq) {
  case HTTPREQ_PUT: /* Let's PUT the data to the server! */
    if(!postsize)
```

[↑ Back to docs](http_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_c_docs.md)

### `Location`

```
    if(conn->bits.close) {
      /* Abort after the headers if "follow Location" is set
         and we are set to close anyway. */
```

[↑ Back to docs](http_c_docs.md)

### `Look`

```
      /*
       * Process Content-Encoding. Look for the values: identity,
       * gzip, deflate, compress, x-gzip and x-compress. x-gzip and
```

[↑ Back to docs](http_c_docs.md)

### `Lying`

```
    if(conn->httpversion != 20)
      infof(data, "Lying server, not serving HTTP/2");
  }
```

[↑ Back to docs](http_c_docs.md)


## M

### `MAX_COOKIE_HEADER_LEN`

```
          add = strlen(co->name) + strlen(co->value) + 1;
          if(clen + add >= MAX_COOKIE_HEADER_LEN) {
            infof(data, "Restricted outg...
```

[↑ Back to docs](http_c_docs.md)

### `MAX_HTTP_RESP_HEADER_SIZE`

```
  size_t bad = 0;
  unsigned int max = MAX_HTTP_RESP_HEADER_SIZE;
  if(delta < MAX_HTTP_RESP_HEADER_SIZE) {
```

[↑ Back to docs](http_c_docs.md)

### `MAY`

```
   * by a colon (":") and the field value. Field names are case-insensitive.
   * The field value MAY be preceded by any amount of LWS, though a singl...
```

[↑ Back to docs](http_c_docs.md)

### `MIME`

```
        ;
      else if(data->state.httpreq == HTTPREQ_POST_MIME &&
              /* this header is sent later */
```

[↑ Back to docs](http_c_docs.md)

### `MIMEKIND_MULTIPART`

```
          ;
      else if(data->state.mimepost->kind == MIMEKIND_MULTIPART)
        cthdr = "multipart/form-data";
```

[↑ Back to docs](http_c_docs.md)

### `MIMESTRATEGY_FORM`

```
      result = Curl_mime_prepare_headers(data, data->state.mimepost, cthdr,
                                         NULL, MIMESTRATEGY_FORM);
      i...
```

[↑ Back to docs](http_c_docs.md)

### `MIME_BODY_ONLY`

```
      /* Read and seek body only. */
      data->state.mimepost->flags |= MIME_BODY_ONLY;

```

[↑ Back to docs](http_c_docs.md)

### `MUST`

```
  /* The If-Modified-Since header family should have their times set in
   * GMT as RFC2616 defines: "All HTTP date/time stamps MUST be
   * represent...
```

[↑ Back to docs](http_c_docs.md)

### `Make`

```
     (httpreq != HTTPREQ_HEAD)) {
    /* Auth is required and we are not authenticated yet. Make a PUT or POST
       with content-length zero as a "p...
```

[↑ Back to docs](http_c_docs.md)

### `Mark`

```
    failf(data, "Empty reply from server");
    /* Mark it as closed to avoid the "left intact" message */
    streamclose(conn, "Empty reply from ser...
```

[↑ Back to docs](http_c_docs.md)

### `Maximum`

```
        if(data->set.max_filesize) {
          failf(data, "Maximum file size exceeded");
          return CURLE_FILESIZE_EXCEEDED;
```

[↑ Back to docs](http_c_docs.md)

### `Maybe`

```
         * TODO: this looks, uhm, wrong. What are we switching to if we
         * did not ask for an Upgrade? Maybe the application provided an
     ...
```

[↑ Back to docs](http_c_docs.md)

### `Mean`

```
   * GMT as RFC2616 defines: "All HTTP date/time stamps MUST be
   * represented in Greenwich Mean Time (GMT), without exception. For the
   * purpose...
```

[↑ Back to docs](http_c_docs.md)

### `Mid`

```
    /* We decided to abort the ongoing transfer */
    streamclose(conn, "Mid-auth HTTP and much data left to send");
    /* FIXME: questionable manip...
```

[↑ Back to docs](http_c_docs.md)

### `Modified`

```
  case CURL_TIMECOND_IFMODSINCE:
    condp = "If-Modified-Since";
    len = 17;
```

[↑ Back to docs](http_c_docs.md)

### `Move`

```

      /* Move forward until first digit or asterisk */
      while(*ptr && !ISDIGIT(*ptr) && *ptr != '*')
```

[↑ Back to docs](http_c_docs.md)


## N

### `NEGOTIATE`

```
     of preference in case of the existence of multiple accepted types. */
  if(avail & CURLAUTH_NEGOTIATE)
    pick->picked = CURLAUTH_NEGOTIATE;
```

[↑ Back to docs](http_c_docs.md)

### `NOT`

```
#else
    return CURLE_NOT_BUILT_IN;
#endif
```

[↑ Back to docs](http_c_docs.md)

### `NOTE`

```

    /* NOTE: this function should set 'done' TRUE, as the other auth
       functions work that way */
```

[↑ Back to docs](http_c_docs.md)

### `NTLM`

```
#endif
  else if(avail & CURLAUTH_NTLM)
    pick->picked = CURLAUTH_NTLM;
```

[↑ Back to docs](http_c_docs.md)

### `NTLMSTATE_NONE`

```
      ongoing_auth = "NTML";
      if((conn->http_ntlm_state != NTLMSTATE_NONE) ||
         (conn->proxy_ntlm_state != NTLMSTATE_NONE)) {
```

[↑ Back to docs](http_c_docs.md)

### `NTLMSTATE_TYPE2`

```
     (((data->req.httpcode == 401) &&
       (conn->http_ntlm_state == NTLMSTATE_TYPE2)) ||
      ((data->req.httpcode == 407) &&
```

[↑ Back to docs](http_c_docs.md)

### `NTML`

```
       (data->state.authhost.picked == CURLAUTH_NTLM)) {
      ongoing_auth = "NTML";
      if((conn->http_ntlm_state != NTLMSTATE_NONE) ||
```

[↑ Back to docs](http_c_docs.md)

### `NULL`

```
  Curl_http_done,                       /* done */
  ZERO_NULL,                            /* do_more */
  Curl_http_connect,                    /* co...
```

[↑ Back to docs](http_c_docs.md)

### `Need`

```
  if(needs_rewind) {
    infof(data, "Need to rewind upload for next request");
    Curl_creader_set_rewind(data, TRUE);
```

[↑ Back to docs](http_c_docs.md)

### `Negotiate`

```
  if(authstatus->picked == CURLAUTH_NEGOTIATE) {
    auth = "Negotiate";
    result = Curl_output_negotiate(data, conn, proxy);
```

[↑ Back to docs](http_c_docs.md)

### `Not`

```
   *
   * Note:
   *
```

[↑ Back to docs](http_c_docs.md)

### `Note`

```
   *
   * Note:
   *
```

[↑ Back to docs](http_c_docs.md)

### `Nov`

```

  /* format: "Tue, 15 Nov 1994 12:45:26 GMT" */
  msnprintf(datestr, sizeof(datestr),
```

[↑ Back to docs](http_c_docs.md)

### `Now`

```

  /* Now set the 'request' pointer to the proper request string */
  if(data->set.str[STRING_CUSTOMREQUEST])
```

[↑ Back to docs](http_c_docs.md)

### `Nul`

```
    /* this is bad, bail out */
    failf(data, "Nul byte in header");
    return CURLE_WEIRD_SERVER_REPLY;
```

[↑ Back to docs](http_c_docs.md)


## O

### `Once`

```
  ** It is possible for authentication to go stale such that the client needs
  ** to reauthenticate. Once that info is available, use it here.
  */
```

[↑ Back to docs](http_c_docs.md)

### `One`

```
    if(v) {
      /* One or more encodings. We check for chunked and/or a compression
         algorithm. */
```

[↑ Back to docs](http_c_docs.md)

### `Other`

```
   * be present. 401 and 407 may be errors, but may be OK
   * depending on how authentication is working. Other codes
   * are definitely errors, so ...
```

[↑ Back to docs](http_c_docs.md)

### `Output`

```
/*
 * Output the correct authentication header depending on the auth type
 * and whether or not it is to a proxy.
```

[↑ Back to docs](http_c_docs.md)

### `Overflow`

```
        streamclose(conn, "overflow content-length");
        infof(data, "Overflow Content-Length: value");
      }
```

[↑ Back to docs](http_c_docs.md)


## P

### `PERFORM`

```
     may be parts of the request that are not yet sent, since we can deal with
     the rest of the request in the PERFORM phase. */
  *done = TRUE;
```

[↑ Back to docs](http_c_docs.md)

### `PORT_HTTP`

```
  ZERO_NULL,                            /* attach connection */
  PORT_HTTP,                            /* defport */
  CURLPROTO_HTTP,               ...
```

[↑ Back to docs](http_c_docs.md)

### `PORT_HTTPS`

```
  ZERO_NULL,                            /* attach connection */
  PORT_HTTPS,                           /* defport */
  CURLPROTO_HTTPS,              ...
```

[↑ Back to docs](http_c_docs.md)

### `POST`

```
     (httpreq != HTTPREQ_HEAD)) {
    /* Auth is required and we are not authenticated yet. Make a PUT or POST
       with content-length zero as a "p...
```

[↑ Back to docs](http_c_docs.md)

### `PROTOPT_ALPN`

```
  CURLPROTO_HTTP,                       /* family */
  PROTOPT_SSL | PROTOPT_CREDSPERREQUEST | PROTOPT_ALPN | /* flags */
  PROTOPT_USERPWDCTRL
```

[↑ Back to docs](http_c_docs.md)

### `PROTOPT_CREDSPERREQUEST`

```
  CURLPROTO_HTTP,                       /* family */
  PROTOPT_CREDSPERREQUEST |             /* flags */
  PROTOPT_USERPWDCTRL
```

[↑ Back to docs](http_c_docs.md)

### `PROTOPT_SSL`

```
  CURLPROTO_HTTP,                       /* family */
  PROTOPT_SSL | PROTOPT_CREDSPERREQUEST | PROTOPT_ALPN | /* flags */
  PROTOPT_USERPWDCTRL
```

[↑ Back to docs](http_c_docs.md)

### `PROTOPT_USERPWDCTRL`

```
  PROTOPT_CREDSPERREQUEST |             /* flags */
  PROTOPT_USERPWDCTRL
};
```

[↑ Back to docs](http_c_docs.md)

### `PROTO_FAMILY_HTTP`

```
  const char *request;
  if((conn->handler->protocol&(PROTO_FAMILY_HTTP|CURLPROTO_FTP)) &&
     data->state.upload)
```

[↑ Back to docs](http_c_docs.md)

### `PUT`

```
     (httpreq != HTTPREQ_HEAD)) {
    /* Auth is required and we are not authenticated yet. Make a PUT or POST
       with content-length zero as a "p...
```

[↑ Back to docs](http_c_docs.md)

### `Parsed`

```
      else
        infof(data, "Parsed STS header fine (%zu entries)",
              data->hsts->list.size);
```

[↑ Back to docs](http_c_docs.md)

### `Pass`

```
 * Returns TRUE if 'headerline' contains the 'header' with given 'content'.
 * Pass headers WITH the colon.
 */
```

[↑ Back to docs](http_c_docs.md)

### `Persistent`

```
#ifdef USE_SPNEGO
    if(HD_IS(hd, hdlen, "Persistent-Auth:")) {
      struct negotiatedata *negdata = &conn->negotiate;
```

[↑ Back to docs](http_c_docs.md)

### `Prepare`

```

      /* Prepare the mime structure headers & set content type. */

```

[↑ Back to docs](http_c_docs.md)

### `Process`

```
      /*
       * Process Content-Encoding. Look for the values: identity,
       * gzip, deflate, compress, x-gzip and x-compress. x-gzip and
```

[↑ Back to docs](http_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](http_c_docs.md)

### `Protocols`

```
    case 101:
      /* Switching Protocols only allowed from HTTP/1.1 */

```

[↑ Back to docs](http_c_docs.md)

### `Provide`

```
 * It takes a connectdata struct as input to see if this is a proxy request or
 * not, as it then might check a different header list. Provide the hea...
```

[↑ Back to docs](http_c_docs.md)

### `Proxy`

```
/*
 * checkProxyHeaders() checks the linked list of custom proxy headers
 * if proxy headers are not available, then it will lookup into http header
```

[↑ Back to docs](http_c_docs.md)


## R

### `RFC`

```
{
  /* RFC2616, section 4.2 says: "Each header field consists of a name followed
   * by a colon (":") and the field value. Field names are case-insen...
```

[↑ Back to docs](http_c_docs.md)

### `RFC2068`

```
       *
       * [RFC2068, section 19.7.1] */
      connkeep(conn, "Connection keep-alive");
```

[↑ Back to docs](http_c_docs.md)

### `RFC2616`

```
{
  /* RFC2616, section 4.2 says: "Each header field consists of a name followed
   * by a colon (":") and the field value. Field names are case-insen...
```

[↑ Back to docs](http_c_docs.md)

### `RFC2732`

```
    /* When building Host: headers, we must put the hostname within
       [brackets] if the hostname is a plain IPv6-address. RFC2732-style. */
    c...
```

[↑ Back to docs](http_c_docs.md)

### `RTSP`

```

#ifndef CURL_DISABLE_RTSP
static statusline
```

[↑ Back to docs](http_c_docs.md)

### `Range`

```
     * got a resume_from value set. The resume value has already created
     * a Range: header that will be passed along. We need to "fast forward"
 ...
```

[↑ Back to docs](http_c_docs.md)

### `Read`

```

      /* Read and seek body only. */
      data->state.mimepost->flags |= MIME_BODY_ONLY;
```

[↑ Back to docs](http_c_docs.md)

### `Reasons`

```
/*
 * Determine if we should use HTTP 1.1 (OR BETTER) for this request. Reasons
 * to avoid it include:
```

[↑ Back to docs](http_c_docs.md)

### `Received`

```
        /* Switching to HTTP/2, where we will get more responses */
        infof(data, "Received 101, Switching to HTTP/2");
        k->upgr101 = UPG...
```

[↑ Back to docs](http_c_docs.md)

### `Refer`

```
  Curl_safefree(data->state.aptr.ref);
  if(data->state.referer && !Curl_checkheaders(data, STRCONST("Referer"))) {
    data->state.aptr.ref = aprintf...
```

[↑ Back to docs](http_c_docs.md)

### `Referer`

```
  Curl_safefree(data->state.aptr.ref);
  if(data->state.referer && !Curl_checkheaders(data, STRCONST("Referer"))) {
    data->state.aptr.ref = aprintf...
```

[↑ Back to docs](http_c_docs.md)

### `Refused`

```
  if(data->req.upgr101 == UPGR101_WS) {
    failf(data, "Refused WebSockets upgrade: %d", k->httpcode);
    result = CURLE_HTTP_RETURNED_ERROR;
```

[↑ Back to docs](http_c_docs.md)

### `Requested`

```
     k->httpcode == 416) {
    /* "Requested Range Not Satisfiable", just proceed and
       pretend this is no error */
```

[↑ Back to docs](http_c_docs.md)

### `Restricted`

```
          if(clen + add >= MAX_COOKIE_HEADER_LEN) {
            infof(data, "Restricted outgoing cookies due to header size, "
                  "'%s'...
```

[↑ Back to docs](http_c_docs.md)

### `Resuming`

```
    /**********************************************************************
     * Resuming upload in HTTP means that we PUT or POST and that we have
...
```

[↑ Back to docs](http_c_docs.md)

### `Retry`

```
  case 'R':
    v = HD_VAL(hd, hdlen, "Retry-After:");
    if(v) {
```

[↑ Back to docs](http_c_docs.md)

### `Returns`

```
 * Strip off leading and trailing whitespace from the value in the
 * given HTTP header line and return a strdupped copy. Returns NULL in
 * case of a...
```

[↑ Back to docs](http_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](http_c_docs.md)

### `SSL`

```

#ifdef USE_SSL
/*
```

[↑ Back to docs](http_c_docs.md)

### `STATUS_BAD`

```
  STATUS_DONE, /* a status line was read */
  STATUS_BAD /* not a status line */
} statusline;
```

[↑ Back to docs](http_c_docs.md)

### `STATUS_DONE`

```
  STATUS_UNKNOWN, /* not enough data to tell yet */
  STATUS_DONE, /* a status line was read */
  STATUS_BAD /* not a status line */
```

[↑ Back to docs](http_c_docs.md)

### `STATUS_UNKNOWN`

```
typedef enum {
  STATUS_UNKNOWN, /* not enough data to tell yet */
  STATUS_DONE, /* a status line was read */
```

[↑ Back to docs](http_c_docs.md)

### `STRCONST`

```
      (proxy && conn->bits.proxy_user_passwd &&
       !Curl_checkProxyheaders(data, conn, STRCONST("Proxy-authorization"))) ||
#endif
```

[↑ Back to docs](http_c_docs.md)

### `STRING_BEARER`

```
  *userp = aprintf("Authorization: Bearer %s\r\n",
                   data->set.str[STRING_BEARER]);

```

[↑ Back to docs](http_c_docs.md)

### `STRING_COOKIE`

```
  bool linecap = FALSE;
  if(data->set.str[STRING_COOKIE] &&
     !Curl_checkheaders(data, STRCONST("Cookie")))
```

[↑ Back to docs](http_c_docs.md)

### `STRING_CUSTOMREQUEST`

```
  /* Now set the 'request' pointer to the proper request string */
  if(data->set.str[STRING_CUSTOMREQUEST])
    request = data->set.str[STRING_CUSTOM...
```

[↑ Back to docs](http_c_docs.md)

### `STRING_ENCODING`

```
  if(!Curl_checkheaders(data, STRCONST("Accept-Encoding")) &&
     data->set.str[STRING_ENCODING]) {
    Curl_safefree(data->state.aptr.accept_encodin...
```

[↑ Back to docs](http_c_docs.md)

### `STRING_TARGET`

```

  if(data->set.str[STRING_TARGET]) {
    path = data->set.str[STRING_TARGET];
```

[↑ Back to docs](http_c_docs.md)

### `STRING_USERAGENT`

```
                  data->state.aptr.rangeline:"",
                  (data->set.str[STRING_USERAGENT] &&
                   *data->set.str[STRING_USERAG...
```

[↑ Back to docs](http_c_docs.md)

### `STS`

```

  return Curl_conn_connect(data, FIRSTSOCKET, FALSE, done);
}
```

[↑ Back to docs](http_c_docs.md)

### `Satisfiable`

```
     k->httpcode == 416) {
    /* "Requested Range Not Satisfiable", just proceed and
       pretend this is no error */
```

[↑ Back to docs](http_c_docs.md)

### `Sec`

```
       * gzip, deflate, compress, x-gzip and x-compress. x-gzip and
       * x-compress are the same as gzip and compress. (Sec 3.5 RFC
       * 2616)...
```

[↑ Back to docs](http_c_docs.md)

### `Section`

```
     * "Transfer-Encoding MAY be sent in a response to a HEAD request or
     *  in a 304 (Not Modified) response (Section 15.4.5 of [HTTP]) to a
    ...
```

[↑ Back to docs](http_c_docs.md)

### `Security`

```
            )
        )? HD_VAL(hd, hdlen, "Strict-Transport-Security:") : NULL;
    if(v) {
```

[↑ Back to docs](http_c_docs.md)

### `See`

```
       * a backward compatibility decision to earlier versions where
       * chunking disregarded this. See issue #13229. */
      bool chunked = FAL...
```

[↑ Back to docs](http_c_docs.md)

### `Send`

```
#ifndef CURL_DISABLE_PROXY
  /* Send proxy authentication header if needed */
  if(conn->bits.httpproxy &&
```

[↑ Back to docs](http_c_docs.md)

### `Server`

```
    infof(data, "%s auth using %s with user '%s'",
          proxy ? "Proxy" : "Server", auth,
          proxy ? (data->state.aptr.proxyuser ?
```

[↑ Back to docs](http_c_docs.md)

### `Set`

```
  if(!result) {
    Curl_pgrsSetUploadSize(data, req_clen);
    if(announced_exp100)
```

[↑ Back to docs](http_c_docs.md)

### `Simulate`

```
      data->info.httpcode = 304;
      infof(data, "Simulate an HTTP 304 response");
      /* we abort the transfer before it is completed == we ruin ...
```

[↑ Back to docs](http_c_docs.md)

### `Simulated`

```
         reuse ability. Close the connection */
      streamclose(conn, "Simulated 304 handling");
      return CURLE_OK;
```

[↑ Back to docs](http_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
