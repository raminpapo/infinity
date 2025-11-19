# Keywords Index: getinfo.c

**Source:** `third_party/curl/lib/getinfo.c`
**Total Keywords:** 420

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](getinfo_c_docs.md)

### `actual`

```
       This pointer was copied from the connectdata structure by FTP.
       The actual string may be free()ed by subsequent libcurl calls so
       i...
```

[↑ Back to docs](getinfo_c_docs.md)

### `address`

```
  case CURLINFO_PRIMARY_IP:
    /* Return the ip address of the most recent (primary) connection */
    *param_charp = data->info.primary.remote_ip;
```

[↑ Back to docs](getinfo_c_docs.md)

### `all`

```
 *
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info var...
```

[↑ Back to docs](getinfo_c_docs.md)

### `allow`

```
  }
  /* use another variable for this to allow different values */
  timestr = getenv("CURL_DEBUG_SIZE");
```

[↑ Back to docs](getinfo_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getinfo_c_docs.md)

### `another`

```
  }
  /* use another variable for this to allow different values */
  timestr = getenv("CURL_DEBUG_SIZE");
```

[↑ Back to docs](getinfo_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getinfo_c_docs.md)

### `area`

```
       The actual string may be free()ed by subsequent libcurl calls so
       it must be copied to a safer area before the next libcurl call.
       ...
```

[↑ Back to docs](getinfo_c_docs.md)

### `arg`

```
{
  va_list arg;
  long *param_longp = NULL;
```

[↑ Back to docs](getinfo_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getinfo_c_docs.md)


## B

### `backend`

```
      *tsip = tsi;
      tsi->backend = Curl_ssl_backend();
      tsi->internals = NULL;
```

[↑ Back to docs](getinfo_c_docs.md)

### `badness`

```
    else
      /* this interface is documented to return -1 in case of badness, which
         may not be the same as the CURL_SOCKET_BAD value */
```

[↑ Back to docs](getinfo_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](getinfo_c_docs.md)

### `been`

```
  case CURLINFO_REDIRECT_URL:
    /* Return the URL this request would have been redirected to if that
       option had been enabled! */
```

[↑ Back to docs](getinfo_c_docs.md)

### `before`

```
       The actual string may be free()ed by subsequent libcurl calls so
       it must be copied to a safer area before the next libcurl call.
       ...
```

[↑ Back to docs](getinfo_c_docs.md)

### `beginning`

```
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info variab...
```

[↑ Back to docs](getinfo_c_docs.md)

### `bit`

```

    /* note: this is not a good conversion for systems with 64-bit sockets and
       32-bit longs */
```

[↑ Back to docs](getinfo_c_docs.md)

### `break`

```
    *param_charp = data->state.url?data->state.url:(char *)"";
    break;
  case CURLINFO_EFFECTIVE_METHOD: {
```

[↑ Back to docs](getinfo_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
  if(!data)
    return CURLE_BAD_FUNCTION_ARGUMENT;

```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLE_OK`

```
#endif
  return CURLE_OK;
}
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
  default:
    return CURLE_UNKNOWN_OPTION;
  }
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO`

```

static CURLcode getinfo_char(struct Curl_easy *data, CURLINFO info,
                             const char **param_charp)
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_ACTIVESOCKET`

```
  switch(info) {
  case CURLINFO_ACTIVESOCKET:
    *param_socketp = Curl_getconnectinfo(data, NULL);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_APPCONNECT_TIME`

```
    case CURLINFO_CONNECT_TIME_T:
    case CURLINFO_APPCONNECT_TIME_T:
    case CURLINFO_PRETRANSFER_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_APPCONNECT_TIME_T`

```
    case CURLINFO_CONNECT_TIME_T:
    case CURLINFO_APPCONNECT_TIME_T:
    case CURLINFO_PRETRANSFER_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CAINFO`

```
    break;
  case CURLINFO_CAINFO:
#ifdef CURL_CA_BUNDLE
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CAPATH`

```
    break;
  case CURLINFO_CAPATH:
#ifdef CURL_CA_PATH
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CERTINFO`

```
    break;
  case CURLINFO_CERTINFO:
    /* Return the a pointer to the certinfo struct. Not really an slist
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CONDITION_UNMET`

```
    break;
  case CURLINFO_CONDITION_UNMET:
    if(data->info.httpcode == 304)
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CONNECT_TIME`

```
    case CURLINFO_NAMELOOKUP_TIME_T:
    case CURLINFO_CONNECT_TIME_T:
    case CURLINFO_APPCONNECT_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CONNECT_TIME_T`

```
    case CURLINFO_NAMELOOKUP_TIME_T:
    case CURLINFO_CONNECT_TIME_T:
    case CURLINFO_APPCONNECT_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CONN_ID`

```
    break;
  case CURLINFO_CONN_ID:
    *param_offt = data->conn?
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CONTENT_LENGTH_DOWNLOAD`

```
    break;
  case CURLINFO_CONTENT_LENGTH_DOWNLOAD_T:
    *param_offt = (data->progress.flags & PGRS_DL_SIZE_KNOWN)?
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CONTENT_LENGTH_DOWNLOAD_T`

```
    break;
  case CURLINFO_CONTENT_LENGTH_DOWNLOAD_T:
    *param_offt = (data->progress.flags & PGRS_DL_SIZE_KNOWN)?
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CONTENT_LENGTH_UPLOAD`

```
    break;
  case CURLINFO_CONTENT_LENGTH_UPLOAD_T:
    *param_offt = (data->progress.flags & PGRS_UL_SIZE_KNOWN)?
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CONTENT_LENGTH_UPLOAD_T`

```
    break;
  case CURLINFO_CONTENT_LENGTH_UPLOAD_T:
    *param_offt = (data->progress.flags & PGRS_UL_SIZE_KNOWN)?
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_CONTENT_TYPE`

```
    break;
  case CURLINFO_CONTENT_TYPE:
    *param_charp = data->info.contenttype;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_COOKIELIST`

```
    break;
  case CURLINFO_COOKIELIST:
    *param_slistp = Curl_cookie_list(data);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_DOUBLE`

```
    break;
  case CURLINFO_DOUBLE:
    param_doublep = va_arg(arg, double *);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_EFFECTIVE_METHOD`

```
    break;
  case CURLINFO_EFFECTIVE_METHOD: {
    const char *m = data->set.str[STRING_CUSTOMREQUEST];
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_EFFECTIVE_URL`

```
  switch(info) {
  case CURLINFO_EFFECTIVE_URL:
    *param_charp = data->state.url?data->state.url:(char *)"";
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_FILETIME`

```
    break;
  case CURLINFO_FILETIME:
    if(data->info.filetime > LONG_MAX)
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_FILETIME_T`

```
  switch(info) {
  case CURLINFO_FILETIME_T:
    *param_offt = (curl_off_t)data->info.filetime;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_FTP_ENTRY_PATH`

```
    break;
  case CURLINFO_FTP_ENTRY_PATH:
    /* Return the entrypath string from the most recent connection.
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_HEADER_SIZE`

```
    switch(info) {
    case CURLINFO_HEADER_SIZE:
    case CURLINFO_REQUEST_SIZE:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_HTTPAUTH_AVAIL`

```
    break;
  case CURLINFO_HTTPAUTH_AVAIL:
    lptr.to_long = param_longp;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_HTTP_CONNECTCODE`

```
    break;
  case CURLINFO_HTTP_CONNECTCODE:
    *param_longp = data->info.httpproxycode;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_HTTP_VERSION`

```
#endif
  case CURLINFO_HTTP_VERSION:
    switch(data->info.httpversion) {
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_LASTSOCKET`

```
    break;
  case CURLINFO_LASTSOCKET:
    sockfd = Curl_getconnectinfo(data, NULL);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_LOCAL_IP`

```
    break;
  case CURLINFO_LOCAL_IP:
    /* Return the source/local ip address of the most recent (primary)
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_LOCAL_PORT`

```
    switch(info) {
    case CURLINFO_LOCAL_PORT:
      *param_longp = (long)val;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_LONG`

```
    break;
  case CURLINFO_LONG:
    param_longp = va_arg(arg, long *);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_NAMELOOKUP_TIME`

```
    case CURLINFO_TOTAL_TIME_T:
    case CURLINFO_NAMELOOKUP_TIME_T:
    case CURLINFO_CONNECT_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_NAMELOOKUP_TIME_T`

```
    case CURLINFO_TOTAL_TIME_T:
    case CURLINFO_NAMELOOKUP_TIME_T:
    case CURLINFO_CONNECT_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_NUM_CONNECTS`

```
    break;
  case CURLINFO_NUM_CONNECTS:
    *param_longp = data->info.numconnects;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_OFF_T`

```
    break;
  case CURLINFO_OFF_T:
    param_offt = va_arg(arg, curl_off_t *);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_OS_ERRNO`

```
    break;
  case CURLINFO_OS_ERRNO:
    *param_longp = data->state.os_errno;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_PRETRANSFER_TIME`

```
    case CURLINFO_APPCONNECT_TIME_T:
    case CURLINFO_PRETRANSFER_TIME_T:
    case CURLINFO_STARTTRANSFER_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_PRETRANSFER_TIME_T`

```
    case CURLINFO_APPCONNECT_TIME_T:
    case CURLINFO_PRETRANSFER_TIME_T:
    case CURLINFO_STARTTRANSFER_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_PRIMARY_IP`

```
    break;
  case CURLINFO_PRIMARY_IP:
    /* Return the ip address of the most recent (primary) connection */
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_PRIMARY_PORT`

```
    break;
  case CURLINFO_PRIMARY_PORT:
    /* Return the (remote) port of the most recent (primary) connection */
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_PRIVATE`

```
    break;
  case CURLINFO_PRIVATE:
    *param_charp = (char *) data->set.private_data;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_PROTOCOL`

```
    break;
  case CURLINFO_PROTOCOL:
    *param_longp = (long)data->info.conn_protocol;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_PROXYAUTH_AVAIL`

```
    break;
  case CURLINFO_PROXYAUTH_AVAIL:
    lptr.to_long = param_longp;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_PROXY_ERROR`

```
    break;
  case CURLINFO_PROXY_ERROR:
    *param_longp = (long)data->info.pxcode;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_PROXY_SSL_VERIFYRESULT`

```
#ifndef CURL_DISABLE_PROXY
  case CURLINFO_PROXY_SSL_VERIFYRESULT:
    *param_longp = data->set.proxy_ssl.certverifyresult;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_QUEUE_TIME_T`

```
    break;
  case CURLINFO_QUEUE_TIME_T:
    *param_offt = data->progress.t_postqueue;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_REDIRECT_COUNT`

```
#endif
  case CURLINFO_REDIRECT_COUNT:
    *param_longp = data->state.followlocation;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_REDIRECT_TIME`

```
    case CURLINFO_STARTTRANSFER_TIME_T:
    case CURLINFO_REDIRECT_TIME_T:
    case CURLINFO_SPEED_DOWNLOAD_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_REDIRECT_TIME_T`

```
    case CURLINFO_STARTTRANSFER_TIME_T:
    case CURLINFO_REDIRECT_TIME_T:
    case CURLINFO_SPEED_DOWNLOAD_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_REDIRECT_URL`

```
    break;
  case CURLINFO_REDIRECT_URL:
    /* Return the URL this request would have been redirected to if that
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_REFERER`

```
    break;
  case CURLINFO_REFERER:
    /* Return the referrer header for this request, or NULL if unset */
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_REQUEST_SIZE`

```
    case CURLINFO_HEADER_SIZE:
    case CURLINFO_REQUEST_SIZE:
      *param_longp = (long)val;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_RESPONSE_CODE`

```
  switch(info) {
  case CURLINFO_RESPONSE_CODE:
    *param_longp = data->info.httpcode;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_RETRY_AFTER`

```
    break;
  case CURLINFO_RETRY_AFTER:
    *param_offt = data->info.retry_after;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_RTSP_CLIENT_CSEQ`

```
#ifndef CURL_DISABLE_RTSP
  case CURLINFO_RTSP_CLIENT_CSEQ:
    *param_longp = data->state.rtsp_next_client_CSeq;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_RTSP_CSEQ_RECV`

```
    break;
  case CURLINFO_RTSP_CSEQ_RECV:
    *param_longp = data->state.rtsp_CSeq_recv;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_RTSP_SERVER_CSEQ`

```
    break;
  case CURLINFO_RTSP_SERVER_CSEQ:
    *param_longp = data->state.rtsp_next_server_CSeq;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_RTSP_SESSION_ID`

```
    break;
  case CURLINFO_RTSP_SESSION_ID:
#ifndef CURL_DISABLE_RTSP
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SCHEME`

```
    break;
  case CURLINFO_SCHEME:
    *param_charp = data->info.conn_scheme;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SIZE_DOWNLOAD`

```
    break;
  case CURLINFO_SIZE_DOWNLOAD_T:
    *param_offt = data->progress.downloaded;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SIZE_DOWNLOAD_T`

```
    break;
  case CURLINFO_SIZE_DOWNLOAD_T:
    *param_offt = data->progress.downloaded;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SIZE_UPLOAD`

```
    break;
  case CURLINFO_SIZE_UPLOAD_T:
    *param_offt = data->progress.uploaded;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SIZE_UPLOAD_T`

```
    break;
  case CURLINFO_SIZE_UPLOAD_T:
    *param_offt = data->progress.uploaded;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SLIST`

```
    break;
  case CURLINFO_SLIST:
    param_slistp = va_arg(arg, struct curl_slist **);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SOCKET`

```
    break;
  case CURLINFO_SOCKET:
    param_socketp = va_arg(arg, curl_socket_t *);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SPEED_DOWNLOAD`

```
    case CURLINFO_REDIRECT_TIME_T:
    case CURLINFO_SPEED_DOWNLOAD_T:
    case CURLINFO_SPEED_UPLOAD_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SPEED_DOWNLOAD_T`

```
    case CURLINFO_REDIRECT_TIME_T:
    case CURLINFO_SPEED_DOWNLOAD_T:
    case CURLINFO_SPEED_UPLOAD_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SPEED_UPLOAD`

```
    case CURLINFO_SPEED_DOWNLOAD_T:
    case CURLINFO_SPEED_UPLOAD_T:
      *param_offt = (curl_off_t)val;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SPEED_UPLOAD_T`

```
    case CURLINFO_SPEED_DOWNLOAD_T:
    case CURLINFO_SPEED_UPLOAD_T:
      *param_offt = (curl_off_t)val;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SSL_ENGINES`

```
  switch(info) {
  case CURLINFO_SSL_ENGINES:
    *param_slistp = Curl_ssl_engines_list(data);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_SSL_VERIFYRESULT`

```
    break;
  case CURLINFO_SSL_VERIFYRESULT:
    *param_longp = data->set.ssl.certverifyresult;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_STARTTRANSFER_TIME`

```
    case CURLINFO_PRETRANSFER_TIME_T:
    case CURLINFO_STARTTRANSFER_TIME_T:
    case CURLINFO_REDIRECT_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_STARTTRANSFER_TIME_T`

```
    case CURLINFO_PRETRANSFER_TIME_T:
    case CURLINFO_STARTTRANSFER_TIME_T:
    case CURLINFO_REDIRECT_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_STRING`

```
  switch(type) {
  case CURLINFO_STRING:
    param_charp = va_arg(arg, const char **);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_TLS_SESSION`

```
    break;
  case CURLINFO_TLS_SESSION:
  case CURLINFO_TLS_SSL_PTR:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_TLS_SSL_PTR`

```
  case CURLINFO_TLS_SESSION:
  case CURLINFO_TLS_SSL_PTR:
    {
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_TOTAL_TIME`

```
    switch(info) {
    case CURLINFO_TOTAL_TIME_T:
    case CURLINFO_NAMELOOKUP_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_TOTAL_TIME_T`

```
    switch(info) {
    case CURLINFO_TOTAL_TIME_T:
    case CURLINFO_NAMELOOKUP_TIME_T:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_TYPEMASK`

```

  type = CURLINFO_TYPEMASK & (int)info;
  switch(type) {
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_USED_PROXY`

```
    break;
  case CURLINFO_USED_PROXY:
    *param_longp =
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLINFO_XFER_ID`

```
    break;
  case CURLINFO_XFER_ID:
    *param_offt = data->id;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLSSLBACKEND_NONE`

```
#ifdef USE_SSL
      if(conn && tsi->backend != CURLSSLBACKEND_NONE) {
        tsi->internals = Curl_ssl_get_internals(data, FIRSTSOCKET, info, 0);
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_CA_BUNDLE`

```
  case CURLINFO_CAINFO:
#ifdef CURL_CA_BUNDLE
    *param_charp = CURL_CA_BUNDLE;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_CA_PATH`

```
  case CURLINFO_CAPATH:
#ifdef CURL_CA_PATH
    *param_charp = CURL_CA_PATH;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_DEBUG_SIZE`

```
  /* use another variable for this to allow different values */
  timestr = getenv("CURL_DEBUG_SIZE");
  if(timestr) {
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_DISABLE_HTTP`

```
        m = "HEAD";
#ifndef CURL_DISABLE_HTTP
      else {
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_DISABLE_PROXY`

```
    break;
#ifndef CURL_DISABLE_PROXY
  case CURLINFO_PROXY_SSL_VERIFYRESULT:
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_DISABLE_RTSP`

```
  case CURLINFO_RTSP_SESSION_ID:
#ifndef CURL_DISABLE_RTSP
    *param_charp = data->set.str[STRING_RTSP_SESSION_ID];
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_HTTP_VERSION_1_0`

```
    case 10:
      *param_longp = CURL_HTTP_VERSION_1_0;
      break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
    case 11:
      *param_longp = CURL_HTTP_VERSION_1_1;
      break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_HTTP_VERSION_2_0`

```
    case 20:
      *param_longp = CURL_HTTP_VERSION_2_0;
      break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
    case 30:
      *param_longp = CURL_HTTP_VERSION_3;
      break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_HTTP_VERSION_NONE`

```
    default:
      *param_longp = CURL_HTTP_VERSION_NONE;
      break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_SOCKET_BAD`

```
       32-bit longs */
    if(sockfd != CURL_SOCKET_BAD)
      *param_longp = (long)sockfd;
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURL_TIME`

```
#ifdef DEBUGBUILD
  char *timestr = getenv("CURL_TIME");
  if(timestr) {
```

[↑ Back to docs](getinfo_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_initinfo(struct Curl_easy *data)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `Callers`

```
       it must be copied to a safer area before the next libcurl call.
       Callers must never free it themselves. */
    *param_charp = data->state...
```

[↑ Back to docs](getinfo_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `Curl_cookie_list`

```
  case CURLINFO_COOKIELIST:
    *param_slistp = Curl_cookie_list(data);
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_initinfo(struct Curl_easy *data)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `Curl_getconnectinfo`

```
#include "vtls/vtls.h"
#include "connect.h" /* Curl_getconnectinfo() */
#include "progress.h"
```

[↑ Back to docs](getinfo_c_docs.md)

### `Curl_getinfo`

```

CURLcode Curl_getinfo(struct Curl_easy *data, CURLINFO info, ...)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `Curl_initinfo`

```
 */
CURLcode Curl_initinfo(struct Curl_easy *data)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `Curl_ssl_backend`

```
      *tsip = tsi;
      tsi->backend = Curl_ssl_backend();
      tsi->internals = NULL;
```

[↑ Back to docs](getinfo_c_docs.md)

### `Curl_ssl_engines_list`

```
  case CURLINFO_SSL_ENGINES:
    *param_slistp = Curl_ssl_engines_list(data);
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `Curl_ssl_free_certinfo`

```
#ifdef USE_SSL
  Curl_ssl_free_certinfo(data);
#endif
```

[↑ Back to docs](getinfo_c_docs.md)

### `Curl_ssl_get_internals`

```
      if(conn && tsi->backend != CURLSSLBACKEND_NONE) {
        tsi->internals = Curl_ssl_get_internals(data, FIRSTSOCKET, info, 0);
      }
```

[↑ Back to docs](getinfo_c_docs.md)

### `call`

```
 *
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info var...
```

[↑ Back to docs](getinfo_c_docs.md)

### `called`

```
 *
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info var...
```

[↑ Back to docs](getinfo_c_docs.md)

### `calls`

```
       This pointer was copied from the connectdata structure by FTP.
       The actual string may be free()ed by subsequent libcurl calls so
       i...
```

[↑ Back to docs](getinfo_c_docs.md)

### `can`

```
    /* Return the a pointer to the certinfo struct. Not really an slist
       pointer but we can pretend it is here */
    ptr.to_certinfo = &data->i...
```

[↑ Back to docs](getinfo_c_docs.md)

### `case`

```
  switch(info) {
  case CURLINFO_EFFECTIVE_URL:
    *param_charp = data->state.url?data->state.url:(char *)"";
```

[↑ Back to docs](getinfo_c_docs.md)

### `certinfo`

```
#ifdef USE_SSL
  Curl_ssl_free_certinfo(data);
#endif
```

[↑ Back to docs](getinfo_c_docs.md)

### `certs`

```
       pointer but we can pretend it is here */
    ptr.to_certinfo = &data->info.certs;
    *param_slistp = ptr.to_slist;
```

[↑ Back to docs](getinfo_c_docs.md)

### `certverifyresult`

```
  case CURLINFO_SSL_VERIFYRESULT:
    *param_longp = data->set.ssl.certverifyresult;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `char`

```

static CURLcode getinfo_char(struct Curl_easy *data, CURLINFO info,
                             const char **param_charp)
```

[↑ Back to docs](getinfo_c_docs.md)

### `condition`

```
    else
      /* return if the condition prevented the document to get transferred */
      *param_longp = data->info.timecond ? 1L : 0L;
```

[↑ Back to docs](getinfo_c_docs.md)

### `conn`

```
#include "vtls/vtls.h"
#include "connect.h" /* Curl_getconnectinfo() */
#include "progress.h"
```

[↑ Back to docs](getinfo_c_docs.md)

### `conn_protocol`

```
  info->conn_scheme = 0;
  info->conn_protocol = 0;

```

[↑ Back to docs](getinfo_c_docs.md)

### `conn_scheme`

```

  info->conn_scheme = 0;
  info->conn_protocol = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `connect`

```
#include "vtls/vtls.h"
#include "connect.h" /* Curl_getconnectinfo() */
#include "progress.h"
```

[↑ Back to docs](getinfo_c_docs.md)

### `connectdata`

```
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdata structure by FTP.
       The a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `connection`

```
  case CURLINFO_FTP_ENTRY_PATH:
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdat...
```

[↑ Back to docs](getinfo_c_docs.md)

### `connection_id`

```
    *param_offt = data->conn?
      data->conn->connection_id : data->state.recent_conn_id;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `const`

```
static CURLcode getinfo_char(struct Curl_easy *data, CURLINFO info,
                             const char **param_charp)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `contenttype`

```

  free(info->contenttype);
  info->contenttype = NULL;
```

[↑ Back to docs](getinfo_c_docs.md)

### `conversion`

```

    /* note: this is not a good conversion for systems with 64-bit sockets and
       32-bit longs */
```

[↑ Back to docs](getinfo_c_docs.md)

### `copied`

```
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdata structure by FTP.
       The a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](getinfo_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `curl_certinfo`

```
  union {
    struct curl_certinfo *to_certinfo;
    struct curl_slist    *to_slist;
```

[↑ Back to docs](getinfo_c_docs.md)

### `curl_easy_duphandle`

```
 *
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info var...
```

[↑ Back to docs](getinfo_c_docs.md)

### `curl_easy_reset`

```
 *
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info var...
```

[↑ Back to docs](getinfo_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](getinfo_c_docs.md)

### `curl_off_t`

```
static CURLcode getinfo_offt(struct Curl_easy *data, CURLINFO info,
                             curl_off_t *param_offt)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](getinfo_c_docs.md)

### `curl_slist`

```
static CURLcode getinfo_slist(struct Curl_easy *data, CURLINFO info,
                              struct curl_slist **param_slistp)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `curl_socket_t`

```
{
  curl_socket_t sockfd;

```

[↑ Back to docs](getinfo_c_docs.md)

### `curl_tlssessioninfo`

```
    {
      struct curl_tlssessioninfo **tsip = (struct curl_tlssessioninfo **)
                                          param_slistp;
```

[↑ Back to docs](getinfo_c_docs.md)


## D

### `DEBUGBUILD`

```

#ifdef DEBUGBUILD
  char *timestr = getenv("CURL_TIME");
```

[↑ Back to docs](getinfo_c_docs.md)

### `DOUBLE_SECS`

```

#define DOUBLE_SECS(x) (double)(x)/1000000

```

[↑ Back to docs](getinfo_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `data`

```

#include "urldata.h"
#include "getinfo.h"
```

[↑ Back to docs](getinfo_c_docs.md)

### `default`

```
          break;
        default: /* this should never happen */
        case HTTPREQ_GET:
```

[↑ Back to docs](getinfo_c_docs.md)

### `define`

```

#define DOUBLE_SECS(x) (double)(x)/1000000

```

[↑ Back to docs](getinfo_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getinfo_c_docs.md)

### `different`

```
  }
  /* use another variable for this to allow different values */
  timestr = getenv("CURL_DEBUG_SIZE");
```

[↑ Back to docs](getinfo_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getinfo_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](getinfo_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `dlspeed`

```
  case CURLINFO_SPEED_DOWNLOAD_T:
    *param_offt = data->progress.dlspeed;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `document`

```
    else
      /* this interface is documented to return -1 in case of badness, which
         may not be the same as the CURL_SOCKET_BAD value */
```

[↑ Back to docs](getinfo_c_docs.md)

### `documented`

```
    else
      /* this interface is documented to return -1 in case of badness, which
         may not be the same as the CURL_SOCKET_BAD value */
```

[↑ Back to docs](getinfo_c_docs.md)

### `double`

```

#define DOUBLE_SECS(x) (double)(x)/1000000

```

[↑ Back to docs](getinfo_c_docs.md)

### `downloaded`

```
  case CURLINFO_SIZE_DOWNLOAD_T:
    *param_offt = data->progress.downloaded;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `else`

```
#ifndef CURL_DISABLE_HTTP
      else {
        switch(data->state.httpreq) {
```

[↑ Back to docs](getinfo_c_docs.md)

### `enabled`

```
    /* Return the URL this request would have been redirected to if that
       option had been enabled! */
    *param_charp = data->info.wouldredirec...
```

[↑ Back to docs](getinfo_c_docs.md)

### `endif`

```
  Curl_ssl_free_certinfo(data);
#endif
  return CURLE_OK;
```

[↑ Back to docs](getinfo_c_docs.md)

### `entrypath`

```
  case CURLINFO_FTP_ENTRY_PATH:
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdat...
```

[↑ Back to docs](getinfo_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](getinfo_c_docs.md)


## F

### `FALSE`

```
  info->filetime = -1; /* -1 is an illegal time and thus means unknown */
  info->timecond = FALSE;

```

[↑ Back to docs](getinfo_c_docs.md)

### `FIRSTSOCKET`

```
      if(conn && tsi->backend != CURLSSLBACKEND_NONE) {
        tsi->internals = Curl_ssl_get_internals(data, FIRSTSOCKET, info, 0);
      }
```

[↑ Back to docs](getinfo_c_docs.md)

### `FTP`

```
    break;
  case CURLINFO_FTP_ENTRY_PATH:
    /* Return the entrypath string from the most recent connection.
```

[↑ Back to docs](getinfo_c_docs.md)

### `false`

```
  pro->t_redirect = 0;
  pro->is_t_startransfer_set = false;

```

[↑ Back to docs](getinfo_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getinfo_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](getinfo_c_docs.md)

### `filetime`

```
  info->httpversion = 0;
  info->filetime = -1; /* -1 is an illegal time and thus means unknown */
  info->timecond = FALSE;
```

[↑ Back to docs](getinfo_c_docs.md)

### `flags`

```
  case CURLINFO_CONTENT_LENGTH_DOWNLOAD_T:
    *param_offt = (data->progress.flags & PGRS_DL_SIZE_KNOWN)?
      data->progress.size_dl:-1;
```

[↑ Back to docs](getinfo_c_docs.md)

### `followlocation`

```
  case CURLINFO_REDIRECT_COUNT:
    *param_longp = data->state.followlocation;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `for`

```
/*
 * Initialize statistical and informational data.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `free`

```

  free(info->contenttype);
  info->contenttype = NULL;
```

[↑ Back to docs](getinfo_c_docs.md)

### `from`

```
  case CURLINFO_FTP_ENTRY_PATH:
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdat...
```

[↑ Back to docs](getinfo_c_docs.md)

### `function`

```
 *
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info var...
```

[↑ Back to docs](getinfo_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](getinfo_c_docs.md)


## G

### `GET`

```
        default: /* this should never happen */
        case HTTPREQ_GET:
          m = "GET";
```

[↑ Back to docs](getinfo_c_docs.md)

### `get`

```
#include "urldata.h"
#include "getinfo.h"

```

[↑ Back to docs](getinfo_c_docs.md)

### `getenv`

```
#ifdef DEBUGBUILD
  char *timestr = getenv("CURL_TIME");
  if(timestr) {
```

[↑ Back to docs](getinfo_c_docs.md)

### `getinfo`

```
#include "urldata.h"
#include "getinfo.h"

```

[↑ Back to docs](getinfo_c_docs.md)

### `getinfo_char`

```

static CURLcode getinfo_char(struct Curl_easy *data, CURLINFO info,
                             const char **param_charp)
```

[↑ Back to docs](getinfo_c_docs.md)

### `getinfo_double`

```

static CURLcode getinfo_double(struct Curl_easy *data, CURLINFO info,
                               double *param_doublep)
```

[↑ Back to docs](getinfo_c_docs.md)

### `getinfo_long`

```

static CURLcode getinfo_long(struct Curl_easy *data, CURLINFO info,
                             long *param_longp)
```

[↑ Back to docs](getinfo_c_docs.md)

### `getinfo_offt`

```

static CURLcode getinfo_offt(struct Curl_easy *data, CURLINFO info,
                             curl_off_t *param_offt)
```

[↑ Back to docs](getinfo_c_docs.md)

### `getinfo_slist`

```

static CURLcode getinfo_slist(struct Curl_easy *data, CURLINFO info,
                              struct curl_slist **param_slistp)
```

[↑ Back to docs](getinfo_c_docs.md)

### `getinfo_socket`

```

static CURLcode getinfo_socket(struct Curl_easy *data, CURLINFO info,
                               curl_socket_t *param_socketp)
```

[↑ Back to docs](getinfo_c_docs.md)

### `good`

```

    /* note: this is not a good conversion for systems with 64-bit sockets and
       32-bit longs */
```

[↑ Back to docs](getinfo_c_docs.md)


## H

### `HEAD`

```
      if(data->set.opt_no_body)
        m = "HEAD";
#ifndef CURL_DISABLE_HTTP
```

[↑ Back to docs](getinfo_c_docs.md)

### `HTTPREQ_GET`

```
        default: /* this should never happen */
        case HTTPREQ_GET:
          m = "GET";
```

[↑ Back to docs](getinfo_c_docs.md)

### `HTTPREQ_HEAD`

```
          break;
        case HTTPREQ_HEAD:
          m = "HEAD";
```

[↑ Back to docs](getinfo_c_docs.md)

### `HTTPREQ_POST`

```
        switch(data->state.httpreq) {
        case HTTPREQ_POST:
        case HTTPREQ_POST_FORM:
```

[↑ Back to docs](getinfo_c_docs.md)

### `HTTPREQ_POST_FORM`

```
        case HTTPREQ_POST:
        case HTTPREQ_POST_FORM:
        case HTTPREQ_POST_MIME:
```

[↑ Back to docs](getinfo_c_docs.md)

### `HTTPREQ_POST_MIME`

```
        case HTTPREQ_POST_FORM:
        case HTTPREQ_POST_MIME:
          m = "POST";
```

[↑ Back to docs](getinfo_c_docs.md)

### `HTTPREQ_PUT`

```
          break;
        case HTTPREQ_PUT:
          m = "PUT";
```

[↑ Back to docs](getinfo_c_docs.md)

### `had`

```
    /* Return the URL this request would have been redirected to if that
       option had been enabled! */
    *param_charp = data->info.wouldredirec...
```

[↑ Back to docs](getinfo_c_docs.md)

### `happen`

```
          break;
        default: /* this should never happen */
        case HTTPREQ_GET:
```

[↑ Back to docs](getinfo_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `header`

```

  info->header_size = 0;
  info->request_size = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `header_size`

```

  info->header_size = 0;
  info->request_size = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `here`

```
    /* Return the a pointer to the certinfo struct. Not really an slist
       pointer but we can pretend it is here */
    ptr.to_certinfo = &data->i...
```

[↑ Back to docs](getinfo_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `httpauthavail`

```
  info->proxyauthavail = 0;
  info->httpauthavail = 0;
  info->numconnects = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `httpcode`

```

  info->httpcode = 0;
  info->httpproxycode = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `httpproxycode`

```
  info->httpcode = 0;
  info->httpproxycode = 0;
  info->httpversion = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `httpreq`

```
      else {
        switch(data->state.httpreq) {
        case HTTPREQ_POST:
```

[↑ Back to docs](getinfo_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `httpversion`

```
  info->httpproxycode = 0;
  info->httpversion = 0;
  info->filetime = -1; /* -1 is an illegal time and thus means unknown */
```

[↑ Back to docs](getinfo_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `Initialize`

```
/*
 * Initialize statistical and informational data.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `ifdef`

```

#ifdef USE_SSL
  Curl_ssl_free_certinfo(data);
```

[↑ Back to docs](getinfo_c_docs.md)

### `ifndef`

```
        m = "HEAD";
#ifndef CURL_DISABLE_HTTP
      else {
```

[↑ Back to docs](getinfo_c_docs.md)

### `illegal`

```
  info->httpversion = 0;
  info->filetime = -1; /* -1 is an illegal time and thus means unknown */
  info->timecond = FALSE;
```

[↑ Back to docs](getinfo_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](getinfo_c_docs.md)

### `info`

```
#include "urldata.h"
#include "getinfo.h"

```

[↑ Back to docs](getinfo_c_docs.md)

### `informational`

```
/*
 * Initialize statistical and informational data.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `int`

```
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdata structure by FTP.
       The a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `interface`

```
    else
      /* this interface is documented to return -1 in case of badness, which
         may not be the same as the CURL_SOCKET_BAD value */
```

[↑ Back to docs](getinfo_c_docs.md)

### `internals`

```
      tsi->backend = Curl_ssl_backend();
      tsi->internals = NULL;

```

[↑ Back to docs](getinfo_c_docs.md)

### `is`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getinfo_c_docs.md)

### `is_t_startransfer_set`

```
  pro->t_redirect = 0;
  pro->is_t_startransfer_set = false;

```

[↑ Back to docs](getinfo_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](getinfo_c_docs.md)


## L

### `LONG_MAX`

```
  case CURLINFO_FILETIME:
    if(data->info.filetime > LONG_MAX)
      *param_longp = LONG_MAX;
```

[↑ Back to docs](getinfo_c_docs.md)

### `LONG_MIN`

```
      *param_longp = LONG_MAX;
    else if(data->info.filetime < LONG_MIN)
      *param_longp = LONG_MIN;
```

[↑ Back to docs](getinfo_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](getinfo_c_docs.md)

### `libcurl`

```
       This pointer was copied from the connectdata structure by FTP.
       The actual string may be free()ed by subsequent libcurl calls so
       i...
```

[↑ Back to docs](getinfo_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getinfo_c_docs.md)

### `local`

```
  info->primary.remote_ip[0] = '\0';
  info->primary.local_ip[0] = '\0';
  info->primary.remote_port = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `local_ip`

```
  info->primary.remote_ip[0] = '\0';
  info->primary.local_ip[0] = '\0';
  info->primary.remote_port = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `local_port`

```
  info->primary.remote_port = 0;
  info->primary.local_port = 0;
  info->retry_after = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `long`

```

static CURLcode getinfo_long(struct Curl_easy *data, CURLINFO info,
                             long *param_longp)
```

[↑ Back to docs](getinfo_c_docs.md)

### `longs`

```
    /* note: this is not a good conversion for systems with 64-bit sockets and
       32-bit longs */
    if(sockfd != CURL_SOCKET_BAD)
```

[↑ Back to docs](getinfo_c_docs.md)

### `lptr`

```
    long          *to_long;
  } lptr;

```

[↑ Back to docs](getinfo_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getinfo_c_docs.md)

### `means`

```
  info->httpversion = 0;
  info->filetime = -1; /* -1 is an illegal time and thus means unknown */
  info->timecond = FALSE;
```

[↑ Back to docs](getinfo_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](getinfo_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getinfo_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getinfo_c_docs.md)

### `most`

```
  case CURLINFO_FTP_ENTRY_PATH:
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdat...
```

[↑ Back to docs](getinfo_c_docs.md)

### `most_recent_ftp_entrypath`

```
       Callers must never free it themselves. */
    *param_charp = data->state.most_recent_ftp_entrypath;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `must`

```
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info variab...
```

[↑ Back to docs](getinfo_c_docs.md)


## N

### `NULL`

```
  free(info->contenttype);
  info->contenttype = NULL;

```

[↑ Back to docs](getinfo_c_docs.md)

### `Not`

```
  case CURLINFO_CERTINFO:
    /* Return the a pointer to the certinfo struct. Not really an slist
       pointer but we can pretend it is here */
```

[↑ Back to docs](getinfo_c_docs.md)

### `never`

```
          break;
        default: /* this should never happen */
        case HTTPREQ_GET:
```

[↑ Back to docs](getinfo_c_docs.md)

### `next`

```
       The actual string may be free()ed by subsequent libcurl calls so
       it must be copied to a safer area before the next libcurl call.
       ...
```

[↑ Back to docs](getinfo_c_docs.md)

### `not`

```
  }
  /* use another variable for this to allow different values */
  timestr = getenv("CURL_DEBUG_SIZE");
```

[↑ Back to docs](getinfo_c_docs.md)

### `note`

```

    /* note: this is not a good conversion for systems with 64-bit sockets and
       32-bit longs */
```

[↑ Back to docs](getinfo_c_docs.md)

### `numconnects`

```
  info->httpauthavail = 0;
  info->numconnects = 0;

```

[↑ Back to docs](getinfo_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getinfo_c_docs.md)

### `opt_no_body`

```
    if(!m) {
      if(data->set.opt_no_body)
        m = "HEAD";
```

[↑ Back to docs](getinfo_c_docs.md)

### `option`

```
    /* Return the URL this request would have been redirected to if that
       option had been enabled! */
    *param_charp = data->info.wouldredirec...
```

[↑ Back to docs](getinfo_c_docs.md)

### `os_errno`

```
  case CURLINFO_OS_ERRNO:
    *param_longp = data->state.os_errno;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)


## P

### `PGRS_DL_SIZE_KNOWN`

```
  case CURLINFO_CONTENT_LENGTH_DOWNLOAD_T:
    *param_offt = (data->progress.flags & PGRS_DL_SIZE_KNOWN)?
      data->progress.size_dl:-1;
```

[↑ Back to docs](getinfo_c_docs.md)

### `PGRS_UL_SIZE_KNOWN`

```
  case CURLINFO_CONTENT_LENGTH_UPLOAD_T:
    *param_offt = (data->progress.flags & PGRS_UL_SIZE_KNOWN)?
      data->progress.size_ul:-1;
```

[↑ Back to docs](getinfo_c_docs.md)

### `POST`

```
        switch(data->state.httpreq) {
        case HTTPREQ_POST:
        case HTTPREQ_POST_FORM:
```

[↑ Back to docs](getinfo_c_docs.md)

### `PUT`

```
          break;
        case HTTPREQ_PUT:
          m = "PUT";
```

[↑ Back to docs](getinfo_c_docs.md)

### `Progress`

```
{
  struct Progress *pro = &data->progress;
  struct PureInfo *info = &data->info;
```

[↑ Back to docs](getinfo_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](getinfo_c_docs.md)

### `PureInfo`

```
 * beginning of a perform session. It must reset the session-info variables,
 * in particular all variables in struct PureInfo.
 */
```

[↑ Back to docs](getinfo_c_docs.md)

### `param_charp`

```
static CURLcode getinfo_char(struct Curl_easy *data, CURLINFO info,
                             const char **param_charp)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `param_doublep`

```
static CURLcode getinfo_double(struct Curl_easy *data, CURLINFO info,
                               double *param_doublep)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `param_longp`

```
static CURLcode getinfo_long(struct Curl_easy *data, CURLINFO info,
                             long *param_longp)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `param_offt`

```
static CURLcode getinfo_offt(struct Curl_easy *data, CURLINFO info,
                             curl_off_t *param_offt)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `param_slistp`

```
static CURLcode getinfo_slist(struct Curl_easy *data, CURLINFO info,
                              struct curl_slist **param_slistp)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `param_socketp`

```
static CURLcode getinfo_socket(struct Curl_easy *data, CURLINFO info,
                               curl_socket_t *param_socketp)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `particular`

```
 * beginning of a perform session. It must reset the session-info variables,
 * in particular all variables in struct PureInfo.
 */
```

[↑ Back to docs](getinfo_c_docs.md)

### `perform`

```
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info variab...
```

[↑ Back to docs](getinfo_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](getinfo_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](getinfo_c_docs.md)

### `pointer`

```
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdata structure by FTP.
       The a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `port`

```
  info->primary.local_ip[0] = '\0';
  info->primary.remote_port = 0;
  info->primary.local_port = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `pretend`

```
    /* Return the a pointer to the certinfo struct. Not really an slist
       pointer but we can pretend it is here */
    ptr.to_certinfo = &data->i...
```

[↑ Back to docs](getinfo_c_docs.md)

### `prevented`

```
    else
      /* return if the condition prevented the document to get transferred */
      *param_longp = data->info.timecond ? 1L : 0L;
```

[↑ Back to docs](getinfo_c_docs.md)

### `primary`

```

  info->primary.remote_ip[0] = '\0';
  info->primary.local_ip[0] = '\0';
```

[↑ Back to docs](getinfo_c_docs.md)

### `private_data`

```
  case CURLINFO_PRIVATE:
    *param_charp = (char *) data->set.private_data;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `pro`

```
#include "connect.h" /* Curl_getconnectinfo() */
#include "progress.h"

```

[↑ Back to docs](getinfo_c_docs.md)

### `progress`

```
#include "connect.h" /* Curl_getconnectinfo() */
#include "progress.h"

```

[↑ Back to docs](getinfo_c_docs.md)

### `proxy_ssl`

```
  case CURLINFO_PROXY_SSL_VERIFYRESULT:
    *param_longp = data->set.proxy_ssl.certverifyresult;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `proxyauthavail`

```
  info->request_size = 0;
  info->proxyauthavail = 0;
  info->httpauthavail = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `ptr`

```
    long          *to_long;
  } lptr;

```

[↑ Back to docs](getinfo_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getinfo_c_docs.md)

### `pxcode`

```
  case CURLINFO_PROXY_ERROR:
    *param_longp = (long)data->info.pxcode;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)


## R

### `Return`

```
  case CURLINFO_FTP_ENTRY_PATH:
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdat...
```

[↑ Back to docs](getinfo_c_docs.md)

### `really`

```
  case CURLINFO_CERTINFO:
    /* Return the a pointer to the certinfo struct. Not really an slist
       pointer but we can pretend it is here */
```

[↑ Back to docs](getinfo_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `recent`

```
  case CURLINFO_FTP_ENTRY_PATH:
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdat...
```

[↑ Back to docs](getinfo_c_docs.md)

### `recent_conn_id`

```
    *param_offt = data->conn?
      data->conn->connection_id : data->state.recent_conn_id;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `redirected`

```
  case CURLINFO_REDIRECT_URL:
    /* Return the URL this request would have been redirected to if that
       option had been enabled! */
```

[↑ Back to docs](getinfo_c_docs.md)

### `referer`

```
    /* Return the referrer header for this request, or NULL if unset */
    *param_charp = data->state.referer;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `referrer`

```
  case CURLINFO_REFERER:
    /* Return the referrer header for this request, or NULL if unset */
    *param_charp = data->state.referer;
```

[↑ Back to docs](getinfo_c_docs.md)

### `remote`

```

  info->primary.remote_ip[0] = '\0';
  info->primary.local_ip[0] = '\0';
```

[↑ Back to docs](getinfo_c_docs.md)

### `remote_ip`

```

  info->primary.remote_ip[0] = '\0';
  info->primary.local_ip[0] = '\0';
```

[↑ Back to docs](getinfo_c_docs.md)

### `remote_port`

```
  info->primary.local_ip[0] = '\0';
  info->primary.remote_port = 0;
  info->primary.local_port = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `request`

```
  info->header_size = 0;
  info->request_size = 0;
  info->proxyauthavail = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `request_size`

```
  info->header_size = 0;
  info->request_size = 0;
  info->proxyauthavail = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `reset`

```
 *
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info var...
```

[↑ Back to docs](getinfo_c_docs.md)

### `result`

```
  case CURLINFO_SSL_VERIFYRESULT:
    *param_longp = data->set.ssl.certverifyresult;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `retry_after`

```
  info->primary.local_port = 0;
  info->retry_after = 0;

```

[↑ Back to docs](getinfo_c_docs.md)

### `return`

```
#endif
  return CURLE_OK;
}
```

[↑ Back to docs](getinfo_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `STRING_CUSTOMREQUEST`

```
  case CURLINFO_EFFECTIVE_METHOD: {
    const char *m = data->set.str[STRING_CUSTOMREQUEST];
    if(!m) {
```

[↑ Back to docs](getinfo_c_docs.md)

### `STRING_RTSP_SESSION_ID`

```
#ifndef CURL_DISABLE_RTSP
    *param_charp = data->set.str[STRING_RTSP_SESSION_ID];
#else
```

[↑ Back to docs](getinfo_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](getinfo_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `safer`

```
       The actual string may be free()ed by subsequent libcurl calls so
       it must be copied to a safer area before the next libcurl call.
       ...
```

[↑ Back to docs](getinfo_c_docs.md)

### `same`

```
      /* this interface is documented to return -1 in case of badness, which
         may not be the same as the CURL_SOCKET_BAD value */
      *param...
```

[↑ Back to docs](getinfo_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getinfo_c_docs.md)

### `session`

```
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info variab...
```

[↑ Back to docs](getinfo_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](getinfo_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `size_dl`

```
    *param_offt = (data->progress.flags & PGRS_DL_SIZE_KNOWN)?
      data->progress.size_dl:-1;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `size_ul`

```
    *param_offt = (data->progress.flags & PGRS_UL_SIZE_KNOWN)?
      data->progress.size_ul:-1;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `slist`

```

static CURLcode getinfo_slist(struct Curl_easy *data, CURLINFO info,
                              struct curl_slist **param_slistp)
```

[↑ Back to docs](getinfo_c_docs.md)

### `sockets`

```

    /* note: this is not a good conversion for systems with 64-bit sockets and
       32-bit longs */
```

[↑ Back to docs](getinfo_c_docs.md)

### `sockfd`

```
{
  curl_socket_t sockfd;

```

[↑ Back to docs](getinfo_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getinfo_c_docs.md)

### `source`

```
  case CURLINFO_LOCAL_IP:
    /* Return the source/local ip address of the most recent (primary)
       connection */
```

[↑ Back to docs](getinfo_c_docs.md)

### `ssl`

```
#ifdef USE_SSL
  Curl_ssl_free_certinfo(data);
#endif
```

[↑ Back to docs](getinfo_c_docs.md)

### `state`

```
  case CURLINFO_EFFECTIVE_URL:
    *param_charp = data->state.url?data->state.url:(char *)"";
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `static`

```

static CURLcode getinfo_char(struct Curl_easy *data, CURLINFO info,
                             const char **param_charp)
```

[↑ Back to docs](getinfo_c_docs.md)

### `statistical`

```
/*
 * Initialize statistical and informational data.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `string`

```
  case CURLINFO_FTP_ENTRY_PATH:
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdat...
```

[↑ Back to docs](getinfo_c_docs.md)

### `strtoul`

```
  if(timestr) {
    unsigned long val = strtoul(timestr, NULL, 10);
    switch(info) {
```

[↑ Back to docs](getinfo_c_docs.md)

### `struct`

```
 * beginning of a perform session. It must reset the session-info variables,
 * in particular all variables in struct PureInfo.
 */
```

[↑ Back to docs](getinfo_c_docs.md)

### `structure`

```
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdata structure by FTP.
       The a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `subsequent`

```
       This pointer was copied from the connectdata structure by FTP.
       The actual string may be free()ed by subsequent libcurl calls so
       i...
```

[↑ Back to docs](getinfo_c_docs.md)

### `switch`

```
{
  switch(info) {
  case CURLINFO_EFFECTIVE_URL:
```

[↑ Back to docs](getinfo_c_docs.md)

### `systems`

```

    /* note: this is not a good conversion for systems with 64-bit sockets and
       32-bit longs */
```

[↑ Back to docs](getinfo_c_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getinfo_c_docs.md)

### `t_appconnect`

```
  pro->t_connect = 0;
  pro->t_appconnect = 0;
  pro->t_pretransfer = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `t_connect`

```
  pro->t_nslookup = 0;
  pro->t_connect = 0;
  pro->t_appconnect = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `t_nslookup`

```

  pro->t_nslookup = 0;
  pro->t_connect = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `t_postqueue`

```
  case CURLINFO_QUEUE_TIME_T:
    *param_offt = data->progress.t_postqueue;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `t_pretransfer`

```
  pro->t_appconnect = 0;
  pro->t_pretransfer = 0;
  pro->t_starttransfer = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `t_redirect`

```
  pro->timespent = 0;
  pro->t_redirect = 0;
  pro->is_t_startransfer_set = false;
```

[↑ Back to docs](getinfo_c_docs.md)

### `t_starttransfer`

```
  pro->t_pretransfer = 0;
  pro->t_starttransfer = 0;
  pro->timespent = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `that`

```
  case CURLINFO_REDIRECT_URL:
    /* Return the URL this request would have been redirected to if that
       option had been enabled! */
```

[↑ Back to docs](getinfo_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getinfo_c_docs.md)

### `themselves`

```
       it must be copied to a safer area before the next libcurl call.
       Callers must never free it themselves. */
    *param_charp = data->state...
```

[↑ Back to docs](getinfo_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `thus`

```
  info->httpversion = 0;
  info->filetime = -1; /* -1 is an illegal time and thus means unknown */
  info->timecond = FALSE;
```

[↑ Back to docs](getinfo_c_docs.md)

### `time`

```
  pro->t_starttransfer = 0;
  pro->timespent = 0;
  pro->t_redirect = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `timecond`

```
  info->filetime = -1; /* -1 is an illegal time and thus means unknown */
  info->timecond = FALSE;

```

[↑ Back to docs](getinfo_c_docs.md)

### `timespent`

```
  pro->t_starttransfer = 0;
  pro->timespent = 0;
  pro->t_redirect = 0;
```

[↑ Back to docs](getinfo_c_docs.md)

### `timestr`

```
#ifdef DEBUGBUILD
  char *timestr = getenv("CURL_TIME");
  if(timestr) {
```

[↑ Back to docs](getinfo_c_docs.md)

### `to_certinfo`

```
  union {
    struct curl_certinfo *to_certinfo;
    struct curl_slist    *to_slist;
```

[↑ Back to docs](getinfo_c_docs.md)

### `to_long`

```
    unsigned long *to_ulong;
    long          *to_long;
  } lptr;
```

[↑ Back to docs](getinfo_c_docs.md)

### `to_slist`

```
    struct curl_certinfo *to_certinfo;
    struct curl_slist    *to_slist;
  } ptr;
```

[↑ Back to docs](getinfo_c_docs.md)

### `to_ulong`

```
  union {
    unsigned long *to_ulong;
    long          *to_long;
```

[↑ Back to docs](getinfo_c_docs.md)

### `transferred`

```
    else
      /* return if the condition prevented the document to get transferred */
      *param_longp = data->info.timecond ? 1L : 0L;
```

[↑ Back to docs](getinfo_c_docs.md)

### `tsi`

```
    {
      struct curl_tlssessioninfo **tsip = (struct curl_tlssessioninfo **)
                                          param_slistp;
```

[↑ Back to docs](getinfo_c_docs.md)

### `tsip`

```
    {
      struct curl_tlssessioninfo **tsip = (struct curl_tlssessioninfo **)
                                          param_slistp;
```

[↑ Back to docs](getinfo_c_docs.md)

### `type`

```

  free(info->contenttype);
  info->contenttype = NULL;
```

[↑ Back to docs](getinfo_c_docs.md)


## U

### `URL`

```
 */
CURLcode Curl_initinfo(struct Curl_easy *data)
{
```

[↑ Back to docs](getinfo_c_docs.md)

### `USE_SSL`

```

#ifdef USE_SSL
  Curl_ssl_free_certinfo(data);
```

[↑ Back to docs](getinfo_c_docs.md)

### `ulspeed`

```
  case CURLINFO_SPEED_UPLOAD_T:
    *param_offt = data->progress.ulspeed;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `union`

```

  union {
    unsigned long *to_ulong;
```

[↑ Back to docs](getinfo_c_docs.md)

### `unknown`

```
  info->httpversion = 0;
  info->filetime = -1; /* -1 is an illegal time and thus means unknown */
  info->timecond = FALSE;
```

[↑ Back to docs](getinfo_c_docs.md)

### `unset`

```
  case CURLINFO_REFERER:
    /* Return the referrer header for this request, or NULL if unset */
    *param_charp = data->state.referer;
```

[↑ Back to docs](getinfo_c_docs.md)

### `unsigned`

```
  union {
    unsigned long *to_ulong;
    long          *to_long;
```

[↑ Back to docs](getinfo_c_docs.md)

### `uploaded`

```
  case CURLINFO_SIZE_UPLOAD_T:
    *param_offt = data->progress.uploaded;
    break;
```

[↑ Back to docs](getinfo_c_docs.md)

### `url`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](getinfo_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "getinfo.h"
```

[↑ Back to docs](getinfo_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getinfo_c_docs.md)

### `used_proxy`

```
#else
      data->info.used_proxy
#endif
```

[↑ Back to docs](getinfo_c_docs.md)


## V

### `va_arg`

```
  case CURLINFO_STRING:
    param_charp = va_arg(arg, const char **);
    if(param_charp)
```

[↑ Back to docs](getinfo_c_docs.md)

### `va_end`

```

  va_end(arg);

```

[↑ Back to docs](getinfo_c_docs.md)

### `va_list`

```
{
  va_list arg;
  long *param_longp = NULL;
```

[↑ Back to docs](getinfo_c_docs.md)

### `va_start`

```

  va_start(arg, info);

```

[↑ Back to docs](getinfo_c_docs.md)

### `val`

```
  if(timestr) {
    unsigned long val = strtoul(timestr, NULL, 10);
    switch(info) {
```

[↑ Back to docs](getinfo_c_docs.md)

### `value`

```
  }
  /* use another variable for this to allow different values */
  timestr = getenv("CURL_DEBUG_SIZE");
```

[↑ Back to docs](getinfo_c_docs.md)

### `values`

```
  }
  /* use another variable for this to allow different values */
  timestr = getenv("CURL_DEBUG_SIZE");
```

[↑ Back to docs](getinfo_c_docs.md)

### `variable`

```
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info variab...
```

[↑ Back to docs](getinfo_c_docs.md)

### `variables`

```
 * This function is called in curl_easy_reset, curl_easy_duphandle and at the
 * beginning of a perform session. It must reset the session-info variab...
```

[↑ Back to docs](getinfo_c_docs.md)

### `vtls`

```

#include "vtls/vtls.h"
#include "connect.h" /* Curl_getconnectinfo() */
```

[↑ Back to docs](getinfo_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](getinfo_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](getinfo_c_docs.md)

### `was`

```
    /* Return the entrypath string from the most recent connection.
       This pointer was copied from the connectdata structure by FTP.
       The a...
```

[↑ Back to docs](getinfo_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](getinfo_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](getinfo_c_docs.md)

### `with`

```

    /* note: this is not a good conversion for systems with 64-bit sockets and
       32-bit longs */
```

[↑ Back to docs](getinfo_c_docs.md)

### `would`

```

  free(info->wouldredirect);
  info->wouldredirect = NULL;
```

[↑ Back to docs](getinfo_c_docs.md)

### `wouldredirect`

```

  free(info->wouldredirect);
  info->wouldredirect = NULL;
```

[↑ Back to docs](getinfo_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](getinfo_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](getinfo_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
