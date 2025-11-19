# Keywords Index: tool_operate.c

**Source:** `third_party/curl/src/tool_operate.c`
**Total Keywords:** 500

---


## A

### `AF_INET`

```
    switch(get_address_family(curlfd)) {
    case AF_INET:
#ifdef IP_TOS
```

[↑ Back to docs](tool_operate_c_docs.md)

### `AF_INET6`

```
      break;
#if defined(IPV6_TCLASS) && defined(AF_INET6)
    case AF_INET6:
```

[↑ Back to docs](tool_operate_c_docs.md)

### `AF_UNSPEC`

```
    return addr.sa_family;
  return AF_UNSPEC;
}
```

[↑ Back to docs](tool_operate_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](tool_operate_c_docs.md)

### `API`

```
        if(config->socks5_gssapi_nec)
          my_setopt_str(curl, CURLOPT_SOCKS5_GSSAPI_NEC, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `ASCII`

```
           !config->use_ascii) {
          /* We get the output to stdout and we have not got the ASCII/text
             flag, then set stdout to be ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `After`

```
               (seconds + retry_after > config->retry_maxtime)) {
              warnf(config->global, "The Retry-After: time would "
                 ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `All`

```
         * This is typically when the FTP server only allows a certain
         * amount of users and we are not one of them. All 4xx codes
         *...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Ask`

```
  if(!result && config->remote_time && outs->s_isreg && outs->filename) {
    /* Ask libcurl if we got a remote file time */
    curl_off_t filetime =...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Avoid`

```

        /* Avoid having this setopt added to the --libcurl source output. */
        result = curl_easy_setopt(curl, CURLOPT_SHARE, share);
```

[↑ Back to docs](tool_operate_c_docs.md)


## B

### `BUFFER_SIZE`

```

#define BUFFER_SIZE (100*1024)

```

[↑ Back to docs](tool_operate_c_docs.md)

### `Bad`

```
        case 500: /* Internal Server Error */
        case 502: /* Bad Gateway */
        case 503: /* Service Unavailable */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Bail`

```

    /* Bail out upon critical errors or --fail-early */
    if(is_fatal_error(returncode) || (returncode && global->fail_early))
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Basic`

```

        /* new in libcurl 7.10.6 (default is Basic) */
        if(config->authtype)
```

[↑ Back to docs](tool_operate_c_docs.md)


## C

### `CAINFO`

```
        if(config->cacert)
          my_setopt_str(curl, CURLOPT_CAINFO, config->cacert);
        if(config->proxy_cacert)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CREATE_DIR_RETRY`

```
        /* new in curl 7.10.7, extended in 7.19.4. Modified to use
           CREATE_DIR_RETRY in 7.49.0 */
        my_setopt(curl, CURLOPT_FTP_CREATE...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLAUTH_ANY`

```
          my_setopt_bitmask(curl, CURLOPT_PROXYAUTH,
                            (long)CURLAUTH_ANY);
        else if(config->proxynegotiate)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLAUTH_BASIC`

```
          my_setopt_bitmask(curl, CURLOPT_PROXYAUTH,
                            (long)CURLAUTH_BASIC);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLAUTH_DIGEST`

```
          my_setopt_bitmask(curl, CURLOPT_PROXYAUTH,
                            (long)CURLAUTH_DIGEST);
        else if(config->proxybasic)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLAUTH_GSSNEGOTIATE`

```
          my_setopt_bitmask(curl, CURLOPT_PROXYAUTH,
                            (long)CURLAUTH_GSSNEGOTIATE);
        else if(config->proxyntlm)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLAUTH_NTLM`

```
          my_setopt_bitmask(curl, CURLOPT_PROXYAUTH,
                            (long)CURLAUTH_NTLM);
        else if(config->proxydigest)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_ABORTED_BY_CALLBACK`

```

          if(ended->abort && (tres == CURLE_ABORTED_BY_CALLBACK) &&
             ended->errorbuffer) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
  case CURLE_FUNCTION_NOT_FOUND:
  case CURLE_BAD_FUNCTION_ARGUMENT:
    /* critical error */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
    else if(config->retry_connrefused &&
            (CURLE_COULDNT_CONNECT == result)) {
      long oserrno = 0;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_COULDNT_RESOLVE_HOST`

```
    if((CURLE_OPERATION_TIMEDOUT == result) ||
       (CURLE_COULDNT_RESOLVE_HOST == result) ||
       (CURLE_COULDNT_RESOLVE_PROXY == result) ||
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_COULDNT_RESOLVE_PROXY`

```
       (CURLE_COULDNT_RESOLVE_HOST == result) ||
       (CURLE_COULDNT_RESOLVE_PROXY == result) ||
       (CURLE_FTP_ACCEPT_TIMEOUT == result))
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_FAILED_INIT`

```
  switch(code) {
  case CURLE_FAILED_INIT:
  case CURLE_OUT_OF_MEMORY:
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_FTP_ACCEPT_TIMEOUT`

```
       (CURLE_COULDNT_RESOLVE_PROXY == result) ||
       (CURLE_FTP_ACCEPT_TIMEOUT == result))
      /* retry timeout always */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_FUNCTION_NOT_FOUND`

```
  case CURLE_UNKNOWN_OPTION:
  case CURLE_FUNCTION_NOT_FOUND:
  case CURLE_BAD_FUNCTION_ARGUMENT:
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_HTTP_RETURNED_ERROR`

```
                  "curl: (%d) The requested URL returned error: %ld\n",
                  CURLE_HTTP_RETURNED_ERROR, code);
        result = CURLE_HTT...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
          config->synthetic_error = TRUE;
          result = CURLE_NOT_BUILT_IN;
          break;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_OK`

```

  return CURLE_OK;
}
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_OPERATION_TIMEDOUT`

```
    long response = 0;
    if((CURLE_OPERATION_TIMEDOUT == result) ||
       (CURLE_COULDNT_RESOLVE_HOST == result) ||
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  case CURLE_FAILED_INIT:
  case CURLE_OUT_OF_MEMORY:
  case CURLE_UNKNOWN_OPTION:
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
              (msg && msg[0]) ? msg : curl_easy_strerror(result));
      if(result == CURLE_PEER_FAILED_VERIFICATION)
        fputs(CURL_CA_CERT_ERROR...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_READ_ERROR`

```
      }
      return CURLE_READ_ERROR;
    }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
  case CURLE_OUT_OF_MEMORY:
  case CURLE_UNKNOWN_OPTION:
  case CURLE_FUNCTION_NOT_FOUND:
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
      else if(res == PARAM_LIBCURL_UNSUPPORTED_PROTOCOL)
        result = CURLE_UNSUPPORTED_PROTOCOL;
      else if(res == PARAM_READ_ERROR)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLE_WRITE_ERROR`

```
    if(!cond_unmet && !tool_create_output_file(outs, config))
      result = CURLE_WRITE_ERROR;
  }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLFTP_CREATE_DIR_NONE`

```
                         CURLFTP_CREATE_DIR_RETRY:
                         CURLFTP_CREATE_DIR_NONE));

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLFTP_CREATE_DIR_RETRY`

```
                  (long)(config->ftp_create_dirs?
                         CURLFTP_CREATE_DIR_RETRY:
                         CURLFTP_CREATE_DIR_NONE)...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLHEADER_SEPARATE`

```
            my_setopt_slist(curl, CURLOPT_PROXYHEADER, config->proxyheaders);
            my_setopt(curl, CURLOPT_HEADEROPT, (long)CURLHEADER_SEPARATE...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLINFO_CONDITION_UNMET`

```
       data because of unmet condition */
    curl_easy_getinfo(curl, CURLINFO_CONDITION_UNMET, &cond_unmet);
    if(!cond_unmet && !tool_create_outpu...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLINFO_FILETIME_T`

```
    curl_off_t filetime = -1;
    curl_easy_getinfo(curl, CURLINFO_FILETIME_T, &filetime);
    setfiletime(filetime, outs->filename, global);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLINFO_OS_ERRNO`

```
      long oserrno = 0;
      curl_easy_getinfo(curl, CURLINFO_OS_ERRNO, &oserrno);
      if(ECONNREFUSED == oserrno)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLINFO_PRIVATE`

```
          CURLcode tres = msg->data.result;
          curl_easy_getinfo(easy, CURLINFO_PRIVATE, (void *)&ended);
          curl_multi_remove_handle(mu...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLINFO_RESPONSE_CODE`

```
      long code = 0;
      curl_easy_getinfo(curl, CURLINFO_RESPONSE_CODE, &code);
      if(code >= 400) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLINFO_RETRY_AFTER`

```
      if(RETRY_HTTP == retry) {
        curl_easy_getinfo(curl, CURLINFO_RETRY_AFTER, &retry_after);
        if(retry_after) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLINFO_SCHEME`

```
      const char *scheme;
      curl_easy_getinfo(curl, CURLINFO_SCHEME, &scheme);
      scheme = proto_token(scheme);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLINFO_TLS_SSL_PTR`

```
     */
    result = curl_easy_getinfo(curltls, CURLINFO_TLS_SSL_PTR,
                               &tls_backend_info);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLM`

```
static CURLcode add_parallel_transfers(struct GlobalConfig *global,
                                       CURLM *multi,
                             ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLM_OK`

```
  CURLM *multi;
  CURLMcode mcode = CURLM_OK;
  CURLcode result = CURLE_OK;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLM_OUT_OF_MEMORY`

```
    if(mcode) {
      DEBUGASSERT(mcode == CURLM_OUT_OF_MEMORY);
      result = CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLMcode`

```
  CURLcode result = CURLE_OK;
  CURLMcode mcode;
  bool sleeping = FALSE;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLMsg`

```
      int rc;
      CURLMsg *msg;
      bool checkmore = FALSE;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_ABSTRACT_UNIX_SOCKET`

```
          if(config->abstract_unix_socket) {
            my_setopt_str(curl, CURLOPT_ABSTRACT_UNIX_SOCKET,
                          config->unix_sock...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_ACCEPT_ENCODING`

```
          if(config->encoding)
            my_setopt_str(curl, CURLOPT_ACCEPT_ENCODING, "");

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_ALTSVC`

```
        if(config->altsvc)
          my_setopt_str(curl, CURLOPT_ALTSVC, config->altsvc);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_APPEND`

```
        my_setopt(curl, CURLOPT_DIRLISTONLY, config->dirlistonly?1L:0L);
        my_setopt(curl, CURLOPT_APPEND, config->ftp_append?1L:0L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_AUTOREFERER`

```
          my_setopt_str(curl, CURLOPT_AWS_SIGV4, config->aws_sigv4);
          my_setopt(curl, CURLOPT_AUTOREFERER, config->autoreferer?1L:0L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_AWS_SIGV4`

```
                    config->unrestricted_auth?1L:0L);
          my_setopt_str(curl, CURLOPT_AWS_SIGV4, config->aws_sigv4);
          my_setopt(curl, C...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_BUFFERSIZE`

```
            if(size)
              my_setopt(curl, CURLOPT_BUFFERSIZE, size);
          }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_CAINFO`

```
        if(config->cacert)
          my_setopt_str(curl, CURLOPT_CAINFO, config->cacert);
        if(config->proxy_cacert)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_CAPATH`

```
        if(config->capath) {
          result = res_setopt_str(curl, CURLOPT_CAPATH, config->capath);
          if(result == CURLE_NOT_BUILT_IN) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_CERTINFO`

```
        if(config->writeout)
          my_setopt_str(curl, CURLOPT_CERTINFO, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_CONNECTTIMEOUT_MS`

```
        /* new in libcurl 7.7: */
        my_setopt(curl, CURLOPT_CONNECTTIMEOUT_MS, config->connecttimeout_ms);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_CONNECT_TO`

```
          /* new in 7.49.0 */
          my_setopt_slist(curl, CURLOPT_CONNECT_TO, config->connect_to);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_COOKIE`

```

          my_setopt_str(curl, CURLOPT_COOKIE, curlx_dyn_ptr(&cookies));
          curlx_dyn_free(&cookies);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_COOKIEFILE`

```
          for(cfl = config->cookiefiles; cfl; cfl = cfl->next)
            my_setopt_str(curl, CURLOPT_COOKIEFILE, cfl->data);
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_COOKIEJAR`

```
        if(config->cookiejar)
          my_setopt_str(curl, CURLOPT_COOKIEJAR, config->cookiejar);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_COOKIESESSION`

```
        /* new in libcurl 7.9.7 */
        my_setopt(curl, CURLOPT_COOKIESESSION, config->cookiesession?1L:0L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_CRLF`

```
        if(config->crlfile)
          my_setopt_str(curl, CURLOPT_CRLFILE, config->crlfile);
        if(config->proxy_crlfile)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_CRLFILE`

```
        if(config->crlfile)
          my_setopt_str(curl, CURLOPT_CRLFILE, config->crlfile);
        if(config->proxy_crlfile)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_CUSTOMREQUEST`

```
        my_setopt(curl, CURLOPT_TIMEVALUE_LARGE, config->condtime);
        my_setopt_str(curl, CURLOPT_CUSTOMREQUEST, config->customrequest);
       ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DEBUGDATA`

```
          my_setopt(curl, CURLOPT_DEBUGFUNCTION, tool_debug_cb);
          my_setopt(curl, CURLOPT_DEBUGDATA, config);
          my_setopt(curl, CURLO...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DEBUGFUNCTION`

```
        if(global->tracetype != TRACE_NONE) {
          my_setopt(curl, CURLOPT_DEBUGFUNCTION, tool_debug_cb);
          my_setopt(curl, CURLOPT_DEBUG...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DEFAULT_PROTOCOL`

```
        if(config->proto_default)
          my_setopt_str(curl, CURLOPT_DEFAULT_PROTOCOL, config->proto_default);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DIRLISTONLY`

```
        my_setopt(curl, CURLOPT_UPLOAD, per->uploadfile?1L:0L);
        my_setopt(curl, CURLOPT_DIRLISTONLY, config->dirlistonly?1L:0L);
        my_se...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DISALLOW_USERNAME_IN_URL`

```
        if(config->disallow_username_in_url)
          my_setopt(curl, CURLOPT_DISALLOW_USERNAME_IN_URL, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DNS_INTERFACE`

```
        if(config->dns_interface)
          my_setopt_str(curl, CURLOPT_DNS_INTERFACE, config->dns_interface);
        if(config->dns_ipv4_addr)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DNS_LOCAL_IP4`

```
        if(config->dns_ipv4_addr)
          my_setopt_str(curl, CURLOPT_DNS_LOCAL_IP4, config->dns_ipv4_addr);
        if(config->dns_ipv6_addr)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DNS_LOCAL_IP6`

```
        if(config->dns_ipv6_addr)
          my_setopt_str(curl, CURLOPT_DNS_LOCAL_IP6, config->dns_ipv6_addr);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DNS_SERVERS`

```
        if(config->dns_servers)
          my_setopt_str(curl, CURLOPT_DNS_SERVERS, config->dns_servers);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DOH_SSL_VERIFYHOST`

```
            my_setopt(curl, CURLOPT_DOH_SSL_VERIFYPEER, 0L);
            my_setopt(curl, CURLOPT_DOH_SSL_VERIFYHOST, 0L);
          }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DOH_SSL_VERIFYPEER`

```
          if(config->doh_insecure_ok) {
            my_setopt(curl, CURLOPT_DOH_SSL_VERIFYPEER, 0L);
            my_setopt(curl, CURLOPT_DOH_SSL_VERIF...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DOH_SSL_VERIFYSTATUS`

```
          if(config->doh_verifystatus)
            my_setopt(curl, CURLOPT_DOH_SSL_VERIFYSTATUS, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_DOH_URL`

```
        if(config->doh_url)
          my_setopt_str(curl, CURLOPT_DOH_URL, config->doh_url);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_ECH`

```
        if(config->ech) /* only if set (optional) */
          my_setopt_str(curl, CURLOPT_ECH, config->ech);
        if(config->ech_public) /* only i...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_ERRORBUFFER`

```
          per->errorbuffer = global_errorbuffer;
          my_setopt(curl, CURLOPT_ERRORBUFFER, global_errorbuffer);
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_EXPECT_100_TIMEOUT_MS`

```
        if(config->expect100timeout_ms > 0)
          my_setopt_str(curl, CURLOPT_EXPECT_100_TIMEOUT_MS,
                        config->expect100time...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FAILONERROR`

```

        my_setopt(curl, CURLOPT_FAILONERROR, config->failonerror?1L:0L);
        my_setopt(curl, CURLOPT_REQUEST_TARGET, config->request_target);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FILETIME`

```
          /* no body or use remote time */
          my_setopt(curl, CURLOPT_FILETIME, 1L);
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FOLLOWLOCATION`

```

          my_setopt(curl, CURLOPT_FOLLOWLOCATION,
                    config->followlocation?1L:0L);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FORBID_REUSE`

```
    if(getenv("CURL_FORBID_REUSE"))
      (void)curl_easy_setopt(per->curl, CURLOPT_FORBID_REUSE, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FTPPORT`

```
        if(proto_ftp)
          my_setopt_str(curl, CURLOPT_FTPPORT, config->ftpport);
        my_setopt(curl, CURLOPT_LOW_SPEED_LIMIT,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FTP_ACCOUNT`

```
        /* curl 7.13.0 */
        my_setopt_str(curl, CURLOPT_FTP_ACCOUNT, config->ftp_account);
        my_setopt(curl, CURLOPT_IGNORE_CONTENT_LENGTH...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FTP_ALTERNATIVE_TO_USER`

```
        /* curl 7.15.5 */
        my_setopt_str(curl, CURLOPT_FTP_ALTERNATIVE_TO_USER,
                      config->ftp_alternative_to_user);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FTP_CREATE_MISSING_DIRS`

```
           CREATE_DIR_RETRY in 7.49.0 */
        my_setopt(curl, CURLOPT_FTP_CREATE_MISSING_DIRS,
                  (long)(config->ftp_create_dirs?
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FTP_FILEMETHOD`

```
        if(proto_ftp)
          my_setopt(curl, CURLOPT_FTP_FILEMETHOD,
                    (long)config->ftp_filemethod);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FTP_SKIP_PASV_IP`

```
        /* curl 7.14.2 */
        my_setopt(curl, CURLOPT_FTP_SKIP_PASV_IP, config->ftp_skip_ip?1L:0L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FTP_SSL_CCC`

```
        if(config->ftp_ssl_ccc)
          my_setopt_enum(curl, CURLOPT_FTP_SSL_CCC,
                         (long)config->ftp_ssl_ccc_mode);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FTP_USE_EPRT`

```
          /* disable it */
          my_setopt(curl, CURLOPT_FTP_USE_EPRT, 0L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FTP_USE_EPSV`

```
          /* disable it */
          my_setopt(curl, CURLOPT_FTP_USE_EPSV, 0L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_FTP_USE_PRET`

```
        if(config->ftp_pret)
          my_setopt(curl, CURLOPT_FTP_USE_PRET, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_GSSAPI_DELEGATION`

```
        if(config->gssapi_delegation)
          my_setopt_str(curl, CURLOPT_GSSAPI_DELEGATION,
                        config->gssapi_delegation);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HAPPY_EYEBALLS_TIMEOUT_MS`

```
        if(config->happy_eyeballs_timeout_ms != CURL_HET_DEFAULT)
          my_setopt(curl, CURLOPT_HAPPY_EYEBALLS_TIMEOUT_MS,
                    con...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HAPROXYPROTOCOL`

```
        if(config->haproxy_protocol)
          my_setopt(curl, CURLOPT_HAPROXYPROTOCOL, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HAPROXY_CLIENT_IP`

```
        if(config->haproxy_clientip)
          my_setopt_str(curl, CURLOPT_HAPROXY_CLIENT_IP,
              config->haproxy_clientip);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HEADERDATA`

```
        my_setopt(curl, CURLOPT_HEADERFUNCTION, tool_header_cb);
        my_setopt(curl, CURLOPT_HEADERDATA, per);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HEADERFUNCTION`

```

        my_setopt(curl, CURLOPT_HEADERFUNCTION, tool_header_cb);
        my_setopt(curl, CURLOPT_HEADERDATA, per);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HEADEROPT`

```
            my_setopt_slist(curl, CURLOPT_PROXYHEADER, config->proxyheaders);
            my_setopt(curl, CURLOPT_HEADEROPT, (long)CURLHEADER_SEPARATE...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HSTS`

```
        if(config->hsts)
          my_setopt_str(curl, CURLOPT_HSTS, config->hsts);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HTTP09_ALLOWED`

```
          /* new in libcurl 7.64.0 */
          my_setopt(curl, CURLOPT_HTTP09_ALLOWED,
                    config->http09_allowed ? 1L : 0L);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HTTPAUTH`

```
        if(config->authtype)
          my_setopt_bitmask(curl, CURLOPT_HTTPAUTH, (long)config->authtype);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HTTPHEADER`

```

        my_setopt_slist(curl, CURLOPT_HTTPHEADER, config->headers);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HTTPPROXYTUNNEL`

```
        /* new in libcurl 7.3 */
        my_setopt(curl, CURLOPT_HTTPPROXYTUNNEL, config->proxytunnel?1L:0L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HTTP_CONTENT_DECODING`

```
        if(config->raw) {
          my_setopt(curl, CURLOPT_HTTP_CONTENT_DECODING, 0L);
          my_setopt(curl, CURLOPT_HTTP_TRANSFER_DECODING, 0L);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HTTP_TRANSFER_DECODING`

```
          my_setopt(curl, CURLOPT_HTTP_CONTENT_DECODING, 0L);
          my_setopt(curl, CURLOPT_HTTP_TRANSFER_DECODING, 0L);
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_HTTP_VERSION`

```
          if(config->httpversion)
            my_setopt_enum(curl, CURLOPT_HTTP_VERSION, config->httpversion);
          else if(feature_http2)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_IGNORE_CONTENT_LENGTH`

```
        my_setopt_str(curl, CURLOPT_FTP_ACCOUNT, config->ftp_account);
        my_setopt(curl, CURLOPT_IGNORE_CONTENT_LENGTH, config->ignorecl?1L:0L);...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_INFILESIZE_LARGE`

```
#endif
      my_setopt(per->curl, CURLOPT_INFILESIZE_LARGE, uploadfilesize);
    }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_INTERFACE`

```
        /* three new ones in libcurl 7.3: */
        my_setopt_str(curl, CURLOPT_INTERFACE, config->iface);
        my_setopt_str(curl, CURLOPT_KRBLEV...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_INTERLEAVEDATA`

```
        my_setopt(curl, CURLOPT_WRITEDATA, per);
        my_setopt(curl, CURLOPT_INTERLEAVEDATA, per);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_IOCTLFUNCTION`

```
        /* in 7.18.0, the CURLOPT_SEEKFUNCTION/DATA pair is taking over what
           CURLOPT_IOCTLFUNCTION/DATA pair previously provided for seekin...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_IPRESOLVE`

```

        my_setopt(curl, CURLOPT_IPRESOLVE, config->ip_version);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_KEYPASSWD`

```

        my_setopt_str(curl, CURLOPT_KEYPASSWD, config->key_passwd);
        my_setopt_str(curl, CURLOPT_PROXY_KEYPASSWD, config->proxy_key_passwd);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_KRBLEVEL`

```
        my_setopt_str(curl, CURLOPT_INTERFACE, config->iface);
        my_setopt_str(curl, CURLOPT_KRBLEVEL, config->krblevel);
        progressbarini...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_LOCALPORT`

```
        if(config->localport) {
          my_setopt(curl, CURLOPT_LOCALPORT, config->localport);
          my_setopt_str(curl, CURLOPT_LOCALPORTRANGE,...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_LOCALPORTRANGE`

```
          my_setopt(curl, CURLOPT_LOCALPORT, config->localport);
          my_setopt_str(curl, CURLOPT_LOCALPORTRANGE, config->localportrange);
      ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_LOGIN_OPTIONS`

```
        if(config->login_options)
          my_setopt_str(curl, CURLOPT_LOGIN_OPTIONS, config->login_options);
        my_setopt_str(curl, CURLOPT_USE...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_LOW_SPEED_LIMIT`

```
          my_setopt_str(curl, CURLOPT_FTPPORT, config->ftpport);
        my_setopt(curl, CURLOPT_LOW_SPEED_LIMIT,
                  config->low_speed_...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_LOW_SPEED_TIME`

```
                  config->low_speed_limit);
        my_setopt(curl, CURLOPT_LOW_SPEED_TIME, config->low_speed_time);
        my_setopt(curl, CURLOPT_M...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_MAIL_AUTH`

```
        if(config->mail_auth)
          my_setopt_str(curl, CURLOPT_MAIL_AUTH, config->mail_auth);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_MAIL_FROM`

```
        if(config->mail_from)
          my_setopt_str(curl, CURLOPT_MAIL_FROM, config->mail_from);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_MAIL_RCPT`

```
        if(config->mail_rcpt)
          my_setopt_slist(curl, CURLOPT_MAIL_RCPT, config->mail_rcpt);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_MAIL_RCPT_ALLOWFAILS`

```
        /* curl 7.69.x */
        my_setopt(curl, CURLOPT_MAIL_RCPT_ALLOWFAILS,
                  config->mail_rcpt_allowfails ? 1L : 0L);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_MAXFILESIZE_LARGE`

```
        if(config->max_filesize)
          my_setopt(curl, CURLOPT_MAXFILESIZE_LARGE,
                    config->max_filesize);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_MAXREDIRS`

```
          /* new in libcurl 7.5 */
          my_setopt(curl, CURLOPT_MAXREDIRS, config->maxredirs);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_MAX_RECV_SPEED_LARGE`

```
                  config->sendpersecond);
        my_setopt(curl, CURLOPT_MAX_RECV_SPEED_LARGE,
                  config->recvpersecond);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_MAX_SEND_SPEED_LARGE`

```
        my_setopt(curl, CURLOPT_LOW_SPEED_TIME, config->low_speed_time);
        my_setopt(curl, CURLOPT_MAX_SEND_SPEED_LARGE,
                  confi...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_MIMEPOST`

```
            if(!result)
              my_setopt_mimepost(curl, CURLOPT_MIMEPOST, config->mimepost);
          }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_MIME_OPTIONS`

```
        if(config->mime_options)
          my_setopt(curl, CURLOPT_MIME_OPTIONS, config->mime_options);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_NETRC`

```
        if(config->netrc_opt)
          my_setopt_enum(curl, CURLOPT_NETRC, (long)CURL_NETRC_OPTIONAL);
        else if(config->netrc || config->netrc...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_NETRC_FILE`

```
        if(config->netrc_file)
          my_setopt_str(curl, CURLOPT_NETRC_FILE, config->netrc_file);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_NEW_FILE_PERMS`

```
        if(config->create_file_mode)
          my_setopt(curl, CURLOPT_NEW_FILE_PERMS, config->create_file_mode);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_NOBODY`

```
        if(config->no_body)
          my_setopt(curl, CURLOPT_NOBODY, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_NOPROGRESS`

```
        my_setopt_str(curl, CURLOPT_URL, per->this_url);
        my_setopt(curl, CURLOPT_NOPROGRESS,
                  global->noprogress || global->s...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_NOPROXY`

```
        /* new in libcurl 7.19.4 */
        my_setopt_str(curl, CURLOPT_NOPROXY, config->noproxy);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_OPENSOCKETFUNCTION`

```
        if(config->mptcp)
          my_setopt(curl, CURLOPT_OPENSOCKETFUNCTION,
                    tool_socket_open_mptcp_cb);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PATH_AS_IS`

```
        if(config->path_as_is)
          my_setopt(curl, CURLOPT_PATH_AS_IS, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PINNEDPUBLICKEY`

```
        if(config->pinnedpubkey)
          my_setopt_str(curl, CURLOPT_PINNEDPUBLICKEY, config->pinnedpubkey);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PIPEWAIT`

```
       will make libcurl prefer multiplexing */
    (void)curl_easy_setopt(per->curl, CURLOPT_PIPEWAIT,
                           global->parallel_co...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_POSTFIELDS`

```
          else {
            my_setopt_str(curl, CURLOPT_POSTFIELDS,
                          curlx_dyn_ptr(&config->postdata));
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_POSTFIELDSIZE_LARGE`

```
                          curlx_dyn_ptr(&config->postdata));
            my_setopt(curl, CURLOPT_POSTFIELDSIZE_LARGE,
                      (curl_off_...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_POSTQUOTE`

```
        my_setopt_slist(curl, CURLOPT_QUOTE, config->quote);
        my_setopt_slist(curl, CURLOPT_POSTQUOTE, config->postquote);
        my_setopt_sl...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_POSTREDIR`

```
            postRedir |= CURL_REDIR_POST_303;
          my_setopt(curl, CURLOPT_POSTREDIR, postRedir);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PREQUOTE`

```
        my_setopt_slist(curl, CURLOPT_POSTQUOTE, config->postquote);
        my_setopt_slist(curl, CURLOPT_PREQUOTE, config->prequote);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PRE_PROXY`

```
        if(config->preproxy)
          my_setopt_str(curl, CURLOPT_PRE_PROXY, config->preproxy);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PRIVATE`

```
                           global->parallel_connect ? 0L : 1L);
    (void)curl_easy_setopt(per->curl, CURLOPT_PRIVATE, per);
    (void)curl_easy_setop...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROTOCOLS_STR`

```
        if(config->proto_present)
          my_setopt_str(curl, CURLOPT_PROTOCOLS_STR, config->proto_str);
        if(config->proto_redir_present)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY`

```

        my_setopt_str(curl, CURLOPT_PROXY, config->proxy);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXYAUTH`

```
        if(config->proxyanyauth)
          my_setopt_bitmask(curl, CURLOPT_PROXYAUTH,
                            (long)CURLAUTH_ANY);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXYHEADER`

```
          if(config->proxyheaders) {
            my_setopt_slist(curl, CURLOPT_PROXYHEADER, config->proxyheaders);
            my_setopt(curl, CURLOPT...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXYTYPE`

```
        if(config->proxy)
          my_setopt_enum(curl, CURLOPT_PROXYTYPE, config->proxyver);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXYUSERPWD`

```

        my_setopt_str(curl, CURLOPT_PROXYUSERPWD, config->proxyuserpwd);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_CAINFO`

```
        if(config->proxy_cacert)
          my_setopt_str(curl, CURLOPT_PROXY_CAINFO, config->proxy_cacert);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_CAPATH`

```
        if(config->proxy_capath || config->capath) {
          result = res_setopt_str(curl, CURLOPT_PROXY_CAPATH,
                                  (...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_CRLFILE`

```
        if(config->proxy_crlfile)
          my_setopt_str(curl, CURLOPT_PROXY_CRLFILE, config->proxy_crlfile);
        else if(config->crlfile) /* CUR...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_KEYPASSWD`

```
        my_setopt_str(curl, CURLOPT_KEYPASSWD, config->key_passwd);
        my_setopt_str(curl, CURLOPT_PROXY_KEYPASSWD, config->proxy_key_passwd);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_SERVICE_NAME`

```
        if(config->proxy_service_name)
          my_setopt_str(curl, CURLOPT_PROXY_SERVICE_NAME,
                        config->proxy_service_name);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_SSLCERT`

```
          my_setopt_str(curl, CURLOPT_SSLCERT, config->cert);
          my_setopt_str(curl, CURLOPT_PROXY_SSLCERT, config->proxy_cert);
          my_s...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_SSLCERTTYPE`

```
          my_setopt_str(curl, CURLOPT_SSLCERTTYPE, config->cert_type);
          my_setopt_str(curl, CURLOPT_PROXY_SSLCERTTYPE,
                      ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_SSLKEY`

```
          my_setopt_str(curl, CURLOPT_SSLKEY, config->key);
          my_setopt_str(curl, CURLOPT_PROXY_SSLKEY, config->proxy_key);
          my_setop...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_SSLKEYTYPE`

```
          my_setopt_str(curl, CURLOPT_SSLKEYTYPE, config->key_type);
          my_setopt_str(curl, CURLOPT_PROXY_SSLKEYTYPE,
                        c...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_SSLVERSION`

```
          if(config->proxy)
            my_setopt_SSLVERSION(curl, CURLOPT_PROXY_SSLVERSION,
                                 config->proxy_ssl_versio...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_SSL_CIPHER_LIST`

```
        if(config->proxy_cipher_list)
          my_setopt_str(curl, CURLOPT_PROXY_SSL_CIPHER_LIST,
                        config->proxy_cipher_list);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_SSL_OPTIONS`

```
            if(mask)
              my_setopt_bitmask(curl, CURLOPT_PROXY_SSL_OPTIONS, mask);
          }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_SSL_VERIFYHOST`

```
            my_setopt(curl, CURLOPT_PROXY_SSL_VERIFYPEER, 0L);
            my_setopt(curl, CURLOPT_PROXY_SSL_VERIFYHOST, 0L);
          }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_SSL_VERIFYPEER`

```
          if(config->proxy_insecure_ok) {
            my_setopt(curl, CURLOPT_PROXY_SSL_VERIFYPEER, 0L);
            my_setopt(curl, CURLOPT_PROXY_SSL...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_TLS13_CIPHERS`

```
        if(config->proxy_cipher13_list)
          my_setopt_str(curl, CURLOPT_PROXY_TLS13_CIPHERS,
                        config->proxy_cipher13_list...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_TLSAUTH_PASSWORD`

```
          if(config->proxy_tls_password)
            my_setopt_str(curl, CURLOPT_PROXY_TLSAUTH_PASSWORD,
                          config->proxy_tls_p...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_TLSAUTH_TYPE`

```
          if(config->proxy_tls_authtype)
            my_setopt_str(curl, CURLOPT_PROXY_TLSAUTH_TYPE,
                          config->proxy_tls_autht...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_PROXY_TLSAUTH_USERNAME`

```
          if(config->proxy_tls_username)
            my_setopt_str(curl, CURLOPT_PROXY_TLSAUTH_USERNAME,
                          config->proxy_tls_u...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_QUICK_EXIT`

```
           output. */
        result = curl_easy_setopt(curl, CURLOPT_QUICK_EXIT, 1L);
        if(result)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_QUOTE`

```
        my_setopt(curl, CURLOPT_CRLF, config->crlf?1L:0L);
        my_setopt_slist(curl, CURLOPT_QUOTE, config->quote);
        my_setopt_slist(curl, ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_RANGE`

```
        my_setopt_str(curl, CURLOPT_USERPWD, config->userpwd);
        my_setopt_str(curl, CURLOPT_RANGE, config->range);
        if(!global->parallel...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_READDATA`

```
         */
        my_setopt(curl, CURLOPT_READDATA, per);
        /* what call to read */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_READFUNCTION`

```

        /* Note that if CURLOPT_READFUNCTION is fread (the default), then
         * lib/telnet.c will Curl_poll() on the input file descriptor
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_REDIR_PROTOCOLS_STR`

```
        if(config->proto_redir_present)
          my_setopt_str(curl, CURLOPT_REDIR_PROTOCOLS_STR,
                        config->proto_redir_str);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_REFERER`

```
        if(proto_http || proto_rtsp) {
          my_setopt_str(curl, CURLOPT_REFERER, config->referer);
          my_setopt_str(curl, CURLOPT_USERAGEN...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_REQUEST_TARGET`

```
        my_setopt(curl, CURLOPT_FAILONERROR, config->failonerror?1L:0L);
        my_setopt(curl, CURLOPT_REQUEST_TARGET, config->request_target);
    ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_RESOLVE`

```
          /* new in 7.21.3 */
          my_setopt_slist(curl, CURLOPT_RESOLVE, config->resolve);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_RESUME_FROM_LARGE`

```
        if(config->use_resume)
          my_setopt(curl, CURLOPT_RESUME_FROM_LARGE, config->resume_from);
        else
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SASL_AUTHZID`

```
        if(config->sasl_authzid)
          my_setopt_str(curl, CURLOPT_SASL_AUTHZID, config->sasl_authzid);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SASL_IR`

```
        if(config->sasl_ir)
          my_setopt(curl, CURLOPT_SASL_IR, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SEEKDATA`

```
           CURLOPT_IOCTLFUNCTION/DATA pair previously provided for seeking */
        my_setopt(curl, CURLOPT_SEEKDATA, per);
        my_setopt(curl, ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SEEKFUNCTION`

```

        /* in 7.18.0, the CURLOPT_SEEKFUNCTION/DATA pair is taking over what
           CURLOPT_IOCTLFUNCTION/DATA pair previously provided for seeki...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SERVICE_NAME`

```
        if(config->service_name)
          my_setopt_str(curl, CURLOPT_SERVICE_NAME,
                        config->service_name);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SHARE`

```
        /* Avoid having this setopt added to the --libcurl source output. */
        result = curl_easy_setopt(curl, CURLOPT_SHARE, share);
        if...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SOCKOPTDATA`

```
          my_setopt(curl, CURLOPT_SOCKOPTFUNCTION, sockopt_callback);
          my_setopt(curl, CURLOPT_SOCKOPTDATA, config);
#else
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SOCKOPTFUNCTION`

```
#if defined(IP_TOS) || defined(IPV6_TCLASS) || defined(SO_PRIORITY)
          my_setopt(curl, CURLOPT_SOCKOPTFUNCTION, sockopt_callback);
          my...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SOCKS5_AUTH`

```
        if(config->socks5_auth)
          my_setopt_bitmask(curl, CURLOPT_SOCKS5_AUTH,
                            (long)config->socks5_auth);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SOCKS5_GSSAPI_NEC`

```
        if(config->socks5_gssapi_nec)
          my_setopt_str(curl, CURLOPT_SOCKS5_GSSAPI_NEC, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSH_COMPRESSION`

```
          if(config->ssh_compression)
            my_setopt(curl, CURLOPT_SSH_COMPRESSION, 1L);
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSH_HOST_PUBLIC_KEY_MD5`

```
             to fail if we are not talking to who we think we should */
          my_setopt_str(curl, CURLOPT_SSH_HOST_PUBLIC_KEY_MD5,
               ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSH_HOST_PUBLIC_KEY_SHA256`

```
             to fail if we are not talking to who we think we should */
          my_setopt_str(curl, CURLOPT_SSH_HOST_PUBLIC_KEY_SHA256,
            ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSH_KNOWNHOSTS`

```
            /* new in curl 7.19.6 */
            result = res_setopt_str(curl, CURLOPT_SSH_KNOWNHOSTS, known);
            curl_free(known);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSH_PRIVATE_KEYFILE`

```
          /* new in libcurl 7.16.1 */
          my_setopt_str(curl, CURLOPT_SSH_PRIVATE_KEYFILE, config->key);
          /* new in libcurl 7.16.1 */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSH_PUBLIC_KEYFILE`

```
          /* new in libcurl 7.16.1 */
          my_setopt_str(curl, CURLOPT_SSH_PUBLIC_KEYFILE, config->pubkey);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSLCERT`

```
              structblob.flags = CURL_BLOB_COPY;
              my_setopt_str(curl, CURLOPT_SSLCERT_BLOB, &structblob);
              /* if test run we...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSLCERTTYPE`

```
          my_setopt_str(curl, CURLOPT_PROXY_SSLCERT, config->proxy_cert);
          my_setopt_str(curl, CURLOPT_SSLCERTTYPE, config->cert_type);
     ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSLCERT_BLOB`

```
              structblob.flags = CURL_BLOB_COPY;
              my_setopt_str(curl, CURLOPT_SSLCERT_BLOB, &structblob);
              /* if test run we...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSLENGINE`

```
        if(config->engine) {
          result = res_setopt_str(curl, CURLOPT_SSLENGINE, config->engine);
          if(result)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSLKEY`

```
              structblob.flags = CURL_BLOB_COPY;
              my_setopt_str(curl, CURLOPT_SSLKEY_BLOB, &structblob);
              /* if test run wel...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSLKEYTYPE`

```
          my_setopt_str(curl, CURLOPT_PROXY_SSLKEY, config->proxy_key);
          my_setopt_str(curl, CURLOPT_SSLKEYTYPE, config->key_type);
         ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSLKEY_BLOB`

```
              structblob.flags = CURL_BLOB_COPY;
              my_setopt_str(curl, CURLOPT_SSLKEY_BLOB, &structblob);
              /* if test run wel...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSLVERSION`

```

          my_setopt_SSLVERSION(curl, CURLOPT_SSLVERSION,
                               config->ssl_version | config->ssl_version_max);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSL_CIPHER_LIST`

```
        if(config->cipher_list)
          my_setopt_str(curl, CURLOPT_SSL_CIPHER_LIST, config->cipher_list);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSL_EC_CURVES`

```
        if(config->ssl_ec_curves)
          my_setopt_str(curl, CURLOPT_SSL_EC_CURVES, config->ssl_ec_curves);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSL_ENABLE_ALPN`

```
        if(config->noalpn) {
          my_setopt(curl, CURLOPT_SSL_ENABLE_ALPN, 0L);
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSL_FALSESTART`

```
          if(config->falsestart)
            my_setopt(curl, CURLOPT_SSL_FALSESTART, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSL_OPTIONS`

```
            if(mask)
              my_setopt_bitmask(curl, CURLOPT_SSL_OPTIONS, mask);
          }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSL_SESSIONID_CACHE`

```
          /* disable it */
          my_setopt(curl, CURLOPT_SSL_SESSIONID_CACHE, 0L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSL_VERIFYHOST`

```
            my_setopt(curl, CURLOPT_SSL_VERIFYPEER, 0L);
            my_setopt(curl, CURLOPT_SSL_VERIFYHOST, 0L);
          }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSL_VERIFYPEER`

```
          if(config->insecure_ok) {
            my_setopt(curl, CURLOPT_SSL_VERIFYPEER, 0L);
            my_setopt(curl, CURLOPT_SSL_VERIFYHOST, 0L);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SSL_VERIFYSTATUS`

```
          if(config->verifystatus)
            my_setopt(curl, CURLOPT_SSL_VERIFYSTATUS, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_STDERR`

```
        customrequest_helper(config, config->httpreq, config->customrequest);
        my_setopt(curl, CURLOPT_STDERR, tool_stderr);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_SUPPRESS_CONNECT_HEADERS`

```

        my_setopt(curl, CURLOPT_SUPPRESS_CONNECT_HEADERS,
                  config->suppress_connect_headers?1L:0L);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TCP_FASTOPEN`

```
        if(config->tcp_fastopen)
          my_setopt(curl, CURLOPT_TCP_FASTOPEN, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TCP_KEEPALIVE`

```
        if(!config->nokeepalive) {
          my_setopt(curl, CURLOPT_TCP_KEEPALIVE, 1L);
          if(config->alivetime) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TCP_KEEPCNT`

```
          if(config->alivecnt)
            my_setopt(curl, CURLOPT_TCP_KEEPCNT, config->alivecnt);
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TCP_KEEPIDLE`

```
          if(config->alivetime) {
            my_setopt(curl, CURLOPT_TCP_KEEPIDLE, config->alivetime);
            my_setopt(curl, CURLOPT_TCP_KEEPIN...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TCP_KEEPINTVL`

```
            my_setopt(curl, CURLOPT_TCP_KEEPIDLE, config->alivetime);
            my_setopt(curl, CURLOPT_TCP_KEEPINTVL, config->alivetime);
         ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TCP_NODELAY`

```
        if(!config->tcp_nodelay)
          my_setopt(curl, CURLOPT_TCP_NODELAY, 0L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TELNETOPTIONS`

```
        /* new in libcurl 7.6.2: */
        my_setopt_slist(curl, CURLOPT_TELNETOPTIONS, config->telnet_options);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TFTP_BLKSIZE`

```
        if(config->tftp_blksize && proto_tftp)
          my_setopt(curl, CURLOPT_TFTP_BLKSIZE, config->tftp_blksize);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TFTP_NO_OPTIONS`

```
        if(config->tftp_no_options && proto_tftp)
          my_setopt(curl, CURLOPT_TFTP_NO_OPTIONS, 1L);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TIMECONDITION`

```

        my_setopt_enum(curl, CURLOPT_TIMECONDITION, (long)config->timecond);
        my_setopt(curl, CURLOPT_TIMEVALUE_LARGE, config->condtime);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TIMEOUT_MS`

```
        }
        my_setopt(curl, CURLOPT_TIMEOUT_MS, config->timeout_ms);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TIMEVALUE_LARGE`

```
        my_setopt_enum(curl, CURLOPT_TIMECONDITION, (long)config->timecond);
        my_setopt(curl, CURLOPT_TIMEVALUE_LARGE, config->condtime);
     ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TLS13_CIPHERS`

```
        if(config->cipher13_list)
          my_setopt_str(curl, CURLOPT_TLS13_CIPHERS, config->cipher13_list);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TLSAUTH_PASSWORD`

```
          if(config->tls_password)
            my_setopt_str(curl, CURLOPT_TLSAUTH_PASSWORD,
                          config->tls_password);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TLSAUTH_TYPE`

```
          if(config->tls_authtype)
            my_setopt_str(curl, CURLOPT_TLSAUTH_TYPE,
                          config->tls_authtype);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TLSAUTH_USERNAME`

```
          if(config->tls_username)
            my_setopt_str(curl, CURLOPT_TLSAUTH_USERNAME,
                          config->tls_username);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TRANSFERTEXT`

```

        my_setopt(curl, CURLOPT_TRANSFERTEXT, config->use_ascii?1L:0L);
        if(config->login_options)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_TRANSFER_ENCODING`

```
          if(config->tr_encoding)
            my_setopt(curl, CURLOPT_TRANSFER_ENCODING, 1L);
          /* new in libcurl 7.64.0 */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_UNIX_SOCKET_PATH`

```
          else {
            my_setopt_str(curl, CURLOPT_UNIX_SOCKET_PATH,
                          config->unix_socket_path);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_UNRESTRICTED_AUTH`

```
                    config->followlocation?1L:0L);
          my_setopt(curl, CURLOPT_UNRESTRICTED_AUTH,
                    config->unrestricted_auth?...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_UPLOAD`

```
        my_setopt(curl, CURLOPT_REQUEST_TARGET, config->request_target);
        my_setopt(curl, CURLOPT_UPLOAD, per->uploadfile?1L:0L);
        my_se...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_URL`

```

        my_setopt_str(curl, CURLOPT_URL, per->this_url);
        my_setopt(curl, CURLOPT_NOPROGRESS,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_USERAGENT`

```
          my_setopt_str(curl, CURLOPT_REFERER, config->referer);
          my_setopt_str(curl, CURLOPT_USERAGENT, config->useragent);
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_USERPWD`

```
          my_setopt_str(curl, CURLOPT_LOGIN_OPTIONS, config->login_options);
        my_setopt_str(curl, CURLOPT_USERPWD, config->userpwd);
        my...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_USE_SSL`

```
        if(config->ftp_ssl_reqd)
          my_setopt_enum(curl, CURLOPT_USE_SSL, (long)CURLUSESSL_ALL);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_VERBOSE`

```
          my_setopt(curl, CURLOPT_DEBUGDATA, config);
          my_setopt(curl, CURLOPT_VERBOSE, 1L);
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_WRITEDATA`

```
        /* where to store */
        my_setopt(curl, CURLOPT_WRITEDATA, per);
        my_setopt(curl, CURLOPT_INTERLEAVEDATA, per);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_WRITEFUNCTION`

```
        /* what call to write */
        my_setopt(curl, CURLOPT_WRITEFUNCTION, tool_write_cb);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_XFERINFODATA`

```
          my_setopt(curl, CURLOPT_XFERINFOFUNCTION, tool_progress_cb);
          my_setopt(curl, CURLOPT_XFERINFODATA, per);
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_XFERINFOFUNCTION`

```
             ourselves! */
          my_setopt(curl, CURLOPT_XFERINFOFUNCTION, tool_progress_cb);
          my_setopt(curl, CURLOPT_XFERINFODATA, per)...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLOPT_XOAUTH2_BEARER`

```
        if(config->oauth_bearer)
          my_setopt_str(curl, CURLOPT_XOAUTH2_BEARER, config->oauth_bearer);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLSH`

```
                                struct OperationConfig *config,
                                CURLSH *share,
                                bool ca...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLSHOPT_SHARE`

```
        if(!result) {
          curl_share_setopt(share, CURLSHOPT_SHARE, CURL_LOCK_DATA_COOKIE);
          curl_share_setopt(share, CURLSHOPT_SHARE, ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLSOCKTYPE_IPCXN`

```
  struct OperationConfig *config = (struct OperationConfig *)clientp;
  if(purpose != CURLSOCKTYPE_IPCXN)
    return CURL_SOCKOPT_OK;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLSSLBACKEND_SCHANNEL`

```
     */
    if(tls_backend_info->backend != CURLSSLBACKEND_SCHANNEL) {
      char *env;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLSSLOPT_ALLOW_BEAST`

```
              (config->ssl_allow_beast ?
               CURLSSLOPT_ALLOW_BEAST : 0) |
              (config->ssl_no_revoke ?
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLSSLOPT_AUTO_CLIENT_CERT`

```
              (config->ssl_auto_client_cert ?
               CURLSSLOPT_AUTO_CLIENT_CERT : 0);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLSSLOPT_NATIVE_CA`

```
              (config->native_ca_store ?
               CURLSSLOPT_NATIVE_CA : 0) |
              (config->ssl_auto_client_cert ?
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLSSLOPT_NO_REVOKE`

```
              (config->ssl_no_revoke ?
               CURLSSLOPT_NO_REVOKE : 0) |
              (config->ssl_revoke_best_effort ?
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLSSLOPT_REVOKE_BEST_EFFORT`

```
              (config->ssl_revoke_best_effort ?
               CURLSSLOPT_REVOKE_BEST_EFFORT : 0) |
              (config->native_ca_store ?
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLU`

```
  CURLcode result = CURLE_OK;
  CURLU *uh = curl_url();
  const char *proto = NULL;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLUPART_QUERY`

```
              char *updated = NULL;
              uerr = curl_url_set(uh, CURLUPART_QUERY, q, CURLU_APPENDQUERY);
              if(!uerr)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLUPART_SCHEME`

```
                       CURLU_GUESS_SCHEME | CURLU_NON_SUPPORT_SCHEME) &&
         !curl_url_get(uh, CURLUPART_SCHEME, &schemep,
                      ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLUPART_URL`

```

      if(!curl_url_set(uh, CURLUPART_URL, *url,
                       CURLU_GUESS_SCHEME | CURLU_NON_SUPPORT_SCHEME) &&
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLUSESSL_ALL`

```
        if(config->ftp_ssl_reqd)
          my_setopt_enum(curl, CURLOPT_USE_SSL, (long)CURLUSESSL_ALL);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLUSESSL_CONTROL`

```
        else if(config->ftp_ssl_control)
          my_setopt_enum(curl, CURLOPT_USE_SSL, (long)CURLUSESSL_CONTROL);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLUSESSL_TRY`

```
        else if(config->ftp_ssl)
          my_setopt_enum(curl, CURLOPT_USE_SSL, (long)CURLUSESSL_TRY);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLU_APPENDQUERY`

```
              char *updated = NULL;
              uerr = curl_url_set(uh, CURLUPART_QUERY, q, CURLU_APPENDQUERY);
              if(!uerr)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLU_DEFAULT_SCHEME`

```
         !curl_url_get(uh, CURLUPART_SCHEME, &schemep,
                       CURLU_DEFAULT_SCHEME)) {
        if(curl_strequal(schemep, proto_ipfs) |...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLU_GUESS_SCHEME`

```
      if(!curl_url_set(uh, CURLUPART_URL, *url,
                       CURLU_GUESS_SCHEME | CURLU_NON_SUPPORT_SCHEME) &&
         !curl_url_get(uh, CU...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLU_NON_SUPPORT_SCHEME`

```
      if(!curl_url_set(uh, CURLUPART_URL, *url,
                       CURLU_GUESS_SCHEME | CURLU_NON_SUPPORT_SCHEME) &&
         !curl_url_get(uh, CU...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLUcode`

```
          if(uh) {
            CURLUcode uerr;
            uerr = curl_url_set(uh, CURLUPART_URL, per->this_url,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_BLOB_COPY`

```
              structblob.len = (size_t)filesize;
              structblob.flags = CURL_BLOB_COPY;
              my_setopt_str(curl, CURLOPT_SSLCERT_BL...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_BUFFERSIZE`

```
#ifdef DEBUGBUILD
          char *env = getenv("CURL_BUFFERSIZE");
          if(env) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_CA_BUNDLE`

```
   * look for the file in two ways:
   * 1: look at the environment variable CURL_CA_BUNDLE for a path
   * 2: if #1 is not found, use the windows API...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_CA_CERT_ERRORMSG`

```

#define CURL_CA_CERT_ERRORMSG                                              \
  "More details here: https://curl.se/docs/sslcerts.html\n\n"           ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_DISABLE_LIBCURL_OPTION`

```
      struct OperationConfig *config = per->config; /* for the macro below */
#ifdef CURL_DISABLE_LIBCURL_OPTION
      (void)config;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_ERROR_SIZE`

```
/* When doing serial transfers, we use a single fixed error area */
static char global_errorbuffer[CURL_ERROR_SIZE];

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_FORBID_REUSE`

```
#ifdef DEBUGBUILD
    if(getenv("CURL_FORBID_REUSE"))
      (void)curl_easy_setopt(per->curl, CURLOPT_FORBID_REUSE, 1L);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_FORMAT_CURL_OFF_T`

```
        notef(config->global,
              "Throwing away %"  CURL_FORMAT_CURL_OFF_T " bytes",
              outs->bytes);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_HET_DEFAULT`

```
        /* new in 7.59.0 */
        if(config->happy_eyeballs_timeout_ms != CURL_HET_DEFAULT)
          my_setopt(curl, CURLOPT_HAPPY_EYEBALLS_TIMEOUT...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_HTTP_VERSION_2TLS`

```
          else if(feature_http2)
            my_setopt_enum(curl, CURLOPT_HTTP_VERSION, CURL_HTTP_VERSION_2TLS);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_LOCK_DATA_CONNECT`

```
                            CURL_LOCK_DATA_SSL_SESSION);
          curl_share_setopt(share, CURLSHOPT_SHARE, CURL_LOCK_DATA_CONNECT);
          curl_s...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_LOCK_DATA_COOKIE`

```
        if(!result) {
          curl_share_setopt(share, CURLSHOPT_SHARE, CURL_LOCK_DATA_COOKIE);
          curl_share_setopt(share, CURLSHOPT_SHARE, ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_LOCK_DATA_DNS`

```
          curl_share_setopt(share, CURLSHOPT_SHARE, CURL_LOCK_DATA_COOKIE);
          curl_share_setopt(share, CURLSHOPT_SHARE, CURL_LOCK_DATA_DNS);
 ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_LOCK_DATA_HSTS`

```
          curl_share_setopt(share, CURLSHOPT_SHARE, CURL_LOCK_DATA_PSL);
          curl_share_setopt(share, CURLSHOPT_SHARE, CURL_LOCK_DATA_HSTS);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_LOCK_DATA_PSL`

```
          curl_share_setopt(share, CURLSHOPT_SHARE, CURL_LOCK_DATA_CONNECT);
          curl_share_setopt(share, CURLSHOPT_SHARE, CURL_LOCK_DATA_PSL);
...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_LOCK_DATA_SSL_SESSION`

```
          curl_share_setopt(share, CURLSHOPT_SHARE,
                            CURL_LOCK_DATA_SSL_SESSION);
          curl_share_setopt(share, CURLSH...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_NETRC_IGNORED`

```
        else
          my_setopt_enum(curl, CURLOPT_NETRC, (long)CURL_NETRC_IGNORED);

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_NETRC_OPTIONAL`

```
        if(config->netrc_opt)
          my_setopt_enum(curl, CURLOPT_NETRC, (long)CURL_NETRC_OPTIONAL);
        else if(config->netrc || config->netrc...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_NETRC_REQUIRED`

```
        else if(config->netrc || config->netrc_file)
          my_setopt_enum(curl, CURLOPT_NETRC, (long)CURL_NETRC_REQUIRED);
        else
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_OFF_T_C`

```
        else
          my_setopt(curl, CURLOPT_RESUME_FROM_LARGE, CURL_OFF_T_C(0));

```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_OFF_T_MAX`

```

            if((CURL_OFF_T_MAX - retry_after < seconds) ||
               (seconds + retry_after > config->retry_maxtime)) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_PROGRESS_BAR`

```

  if((global->progressmode == CURL_PROGRESS_BAR) &&
     per->progressbar.calls)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_REDIR_POST_301`

```
          if(config->post301)
            postRedir |= CURL_REDIR_POST_301;
          if(config->post302)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_REDIR_POST_302`

```
          if(config->post302)
            postRedir |= CURL_REDIR_POST_302;
          if(config->post303)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_REDIR_POST_303`

```
          if(config->post303)
            postRedir |= CURL_REDIR_POST_303;
          my_setopt(curl, CURLOPT_POSTREDIR, postRedir);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_SOCKOPT_OK`

```
  if(purpose != CURLSOCKTYPE_IPCXN)
    return CURL_SOCKOPT_OK;
  (void)config;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURL_UPLOAD_SIZE`

```
    {
      char *ev = getenv("CURL_UPLOAD_SIZE");
      if(ev) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CURLcode`

```

static CURLcode single_transfer(struct GlobalConfig *global,
                                struct OperationConfig *config,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `CWD`

```
   * 2: if #1 is not found, use the windows API function SearchPath()
   *    to find it along the app's path (includes app's dir and CWD)
   *
```

[↑ Back to docs](tool_operate_c_docs.md)

### `C_STMCR`

```
      case FAB$C_VFC:
      case FAB$C_STMCR:
        per->infd = open(per->uploadfile, O_RDONLY | O_BINARY);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `C_VAR`

```
  switch(stat_buf->st_fab_rfm) {
  case FAB$C_VAR:
  case FAB$C_VFC:
```

[↑ Back to docs](tool_operate_c_docs.md)

### `C_VFC`

```
  case FAB$C_VAR:
  case FAB$C_VFC:
    return vms_realfilesize(name, stat_buf);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Calculate`

```
#ifdef __VMS
    /* Calculate the real upload size for VMS */
    per->infd = -1;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Call`

```
/*
 * Call this after a transfer has completed.
 */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Check`

```
/*
 * Check if a given string is a PKCS#11 URI
 */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Cleanup`

```
          if(global->libcurl) {
            /* Cleanup the libcurl source output */
            easysrc_cleanup();
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Close`

```

  /* Close the outs file */
  if(outs->fopened && outs->stream) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Consider`

```
             * The first transfer just clears the file.
             * TODO: Consider placing the file handle inside the
             * OperationConfi...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Could`

```
              result = urlerr_cvt(uerr);
              errorf(global, "(%d) Could not parse the URL, "
                     "failed to set query", res...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Couldn`

```
          else
            warnf(global, "Couldn't find a known_hosts file");
        }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Crappy`

```
           we will clean everything up via exit(), so do not bother with
           slow cleanups. Crappy ones might need to skip this.
           Not...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Create`

```
          }
          /* Create the directory hierarchy, if not pre-existent to a multiple
             file output call */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Curl_nop_stmt`

```
      if(!state->up && !infiles)
        Curl_nop_stmt;
      else {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Curl_poll`

```
        /* Note that if CURLOPT_READFUNCTION is fread (the default), then
         * lib/telnet.c will Curl_poll() on the input file descriptor
      ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Curl_safefree`

```
    }
    Curl_safefree(state->outfiles);
    Curl_safefree(state->uploadfile);
```

[↑ Back to docs](tool_operate_c_docs.md)


## D

### `DATA`

```
        /* where to store */
        my_setopt(curl, CURLOPT_WRITEDATA, per);
        my_setopt(curl, CURLOPT_INTERLEAVEDATA, per);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `DCL`

```
  if(is_vms_shell()) {
    /* VMS DCL shell behavior */
    if(global->silent && !global->showerror)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `DEBUGASSERT`

```
  struct per_transfer *p;
  DEBUGASSERT(transfers);
  DEBUGASSERT(transfersl);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `DEBUGBUILD`

```
#include "dynbuf.h"
#ifdef DEBUGBUILD
#include "easyif.h"  /* for libcurl's debug-only curl_easy_perform_ev() */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `DVD`

```
 * Most posted text files will be small, and binary files like zlib archives
 * and CD/DVD images should be either a STREAM_LF format or a fixed forma...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Danger`

```
            struct_stat fileinfo;
            /* VMS -- Danger, the filesize is only valid for stream files */
            if(0 == stat(per->outfile, ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Discard`

```
#ifdef _WIN32
  /* Discard incomplete UTF-8 sequence buffered from body */
  if(outs->utf8seq[0])
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Dump`

```
  if(!outs->s_isreg && outs->stream) {
    /* Dump standard stream buffered data */
    rc = fflush(outs->stream);
```

[↑ Back to docs](tool_operate_c_docs.md)


## E

### `ECONNREFUSED`

```
      curl_easy_getinfo(curl, CURLINFO_OS_ERRNO, &oserrno);
      if(ECONNREFUSED == oserrno)
        retry = RETRY_CONNREFUSED;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `ENABLE_CURLX_PRINTF`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `ENG`

```
              if(is_pkcs11_uri(config->cert)) {
                config->cert_type = strdup("ENG");
              }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `EOF`

```
 *
 * For fixed files, find out the size of the EOF block and adjust.
 *
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Error`

```
    if(rc)
      warnf(config->global, "Error setting extended attributes on '%s': %s",
            outs->filename, strerror(errno));
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Etag`

```

          /* add Etag from file to list of custom headers */
          pe = add2list(&config->headers, header);
```

[↑ Back to docs](tool_operate_c_docs.md)


## F

### `FAB`

```
  switch(stat_buf->st_fab_rfm) {
  case FAB$C_VAR:
  case FAB$C_VFC:
```

[↑ Back to docs](tool_operate_c_docs.md)

### `FALSE`

```
  /* no error or not critical */
  return FALSE;
}
```

[↑ Back to docs](tool_operate_c_docs.md)

### `FILE`

```
  int ret_stat;
  FILE * file;

```

[↑ Back to docs](tool_operate_c_docs.md)

### `FIXED`

```
     *
     * Reading binary from files can be a problem... Only FIXED, VAR
     * etc WITHOUT implied CC will work. Others need a \n appended to
```

[↑ Back to docs](tool_operate_c_docs.md)

### `FOPENMODE`

```

  /* !checksrc! disable FOPENMODE 1 */
  file = fopen(name, "r"); /* VMS */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `FOPEN_READTEXT`

```
          /* open file for reading: */
          FILE *file = fopen(config->etag_compare_file, FOPEN_READTEXT);
          if(!file && !config->etag_sa...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `FTP`

```
      RETRY_HTTP,
      RETRY_FTP,
      RETRY_LAST /* not used */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Failed`

```
      result = CURLE_WRITE_ERROR;
      errorf(global, "Failed writing body");
    }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `File`

```
     * a fixed file with implied CC needs to have a byte added for every
     * record processed, this can be derived from Filesize & recordsize
     ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Filesize`

```
     * a fixed file with implied CC needs to have a byte added for every
     * record processed, this can be derived from Filesize & recordsize
     ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `FindWin32CACert`

```
      if(!env)
        result = FindWin32CACert(config, tls_backend_info->backend,
                                 TEXT("curl-ca-bundle.crt"));
```

[↑ Back to docs](tool_operate_c_docs.md)

### `For`

```
 *
 * For fixed files, find out the size of the EOF block and adjust.
 *
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Free`

```
    if(state->urls) {
      /* Free list of remaining URLs */
      glob_cleanup(state->urls);
```

[↑ Back to docs](tool_operate_c_docs.md)


## G

### `GETOUT_USEREMOTE`

```

        if(((urlnode->flags&GETOUT_USEREMOTE) ||
            (per->outfile && strcmp("-", per->outfile)))) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Gateway`

```
        case 500: /* Internal Server Error */
        case 502: /* Bad Gateway */
        case 503: /* Service Unavailable */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Get`

```
          if(config->resume_from_current) {
            /* We are told to continue from where we are now. Get the size
               of the file as i...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `GlobalConfig`

```

static CURLcode single_transfer(struct GlobalConfig *global,
                                struct OperationConfig *config,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Got`

```
        /* only show this once */
        warnf(config->global, "Got more output options than URLs");
        warn_more_options = TRUE;
```

[↑ Back to docs](tool_operate_c_docs.md)


## H

### `HAVE_FCNTL_H`

```

#ifdef HAVE_FCNTL_H
#  include <fcntl.h>
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HAVE_FTRUNCATE`

```
        /* truncate file at the position where we started appending */
#ifdef HAVE_FTRUNCATE
        if(ftruncate(fileno(outs->stream), outs->init)) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HAVE_LOCALE_H`

```

#ifdef HAVE_LOCALE_H
#  include <locale.h>
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HAVE_NETINET_IN_H`

```

#ifdef HAVE_NETINET_IN_H
#  include <netinet/in.h>
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HAVE_SETLOCALE`

```

#ifdef HAVE_SETLOCALE
  /* Override locale for number parsing (only) */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HAVE_SYS_SELECT_H`

```

#ifdef HAVE_SYS_SELECT_H
#  include <sys/select.h>
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HAVE_UNISTD_H`

```
#  include <sys/select.h>
#elif defined(HAVE_UNISTD_H)
#  include <unistd.h>
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HTTP`

```
    else if(config->failwithbody) {
      /* if HTTP response >= 400, return error */
      long code = 0;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HTTPREQ_GET`

```
        if(SetHTTPrequest(config,
                          (config->no_body?HTTPREQ_HEAD:HTTPREQ_GET),
                          &config->httpreq)) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HTTPREQ_HEAD`

```
        if(SetHTTPrequest(config,
                          (config->no_body?HTTPREQ_HEAD:HTTPREQ_GET),
                          &config->httpreq)) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HTTPREQ_MIMEPOST`

```
          break;
        case HTTPREQ_MIMEPOST:
          /* free previous remainders */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HTTPREQ_PUT`

```
          }
          if(SetHTTPrequest(config, HTTPREQ_PUT, &config->httpreq)) {
            Curl_safefree(per->uploadfile);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HTTPREQ_SIMPLEPOST`

```
    else {
      if(SetHTTPrequest(config, HTTPREQ_SIMPLEPOST, &config->httpreq))
        result = CURLE_FAILED_INIT;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `HdrCbData`

```
        struct OutStruct *etag_save;
        struct HdrCbData *hdrcbdata = NULL;
        struct OutStruct etag_first;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Here`

```
        state->li++;
        /* Here's looping around each globbed URL */
        if(state->li >= urlnum) {
```

[↑ Back to docs](tool_operate_c_docs.md)


## I

### `IPPROTO_IP`

```
#ifndef SOL_IP
#  define SOL_IP IPPROTO_IP
#endif
```

[↑ Back to docs](tool_operate_c_docs.md)

### `IPPROTO_IPV6`

```
    case AF_INET6:
      result = setsockopt(curlfd, IPPROTO_IPV6, IPV6_TCLASS,
                          (void *)&tos, sizeof(tos));
```

[↑ Back to docs](tool_operate_c_docs.md)

### `IPV6_TCLASS`

```

#if defined(IP_TOS) || defined(IPV6_TCLASS) || defined(SO_PRIORITY)
static int sockopt_callback(void *clientp, curl_socket_t curlfd,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `IP_TOS`

```

#ifdef IP_TOS
static int get_address_family(curl_socket_t sockfd)
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Initialise`

```
      if(global->libcurl) {
        /* Initialise the libcurl source output */
        result = easysrc_init();
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Internal`

```
        case 429: /* Too Many Requests (RFC6585) */
        case 500: /* Internal Server Error */
        case 502: /* Bad Gateway */
```

[↑ Back to docs](tool_operate_c_docs.md)


## J

### `Just`

```
   * We support the environment variable thing for non-Windows platforms
   * too. Just for the sake of it.
   */
```

[↑ Back to docs](tool_operate_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](tool_operate_c_docs.md)


## L

### `LAST`

```

#include "memdebug.h" /* keep this as LAST include */

```

[↑ Back to docs](tool_operate_c_docs.md)

### `LC_ALL`

```
  /* Override locale for number parsing (only) */
  setlocale(LC_ALL, "");
  setlocale(LC_NUMERIC, "C");
```

[↑ Back to docs](tool_operate_c_docs.md)

### `LC_NUMERIC`

```
  setlocale(LC_ALL, "");
  setlocale(LC_NUMERIC, "C");
#endif
```

[↑ Back to docs](tool_operate_c_docs.md)

### `LONG_MAX`

```
          /* store in a 'long', make sure it does not overflow */
          if(retry_after > LONG_MAX/1000)
            sleeptime = LONG_MAX;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_operate_c_docs.md)


## M

### `MAX_COOKIE_LINE`

```
          /* The maximum size needs to match MAX_NAME in cookie.h */
#define MAX_COOKIE_LINE 8200
          curlx_dyn_init(&cookies, MAX_COOKIE_LINE);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `MAX_NAME`

```

          /* The maximum size needs to match MAX_NAME in cookie.h */
#define MAX_COOKIE_LINE 8200
```

[↑ Back to docs](tool_operate_c_docs.md)

### `MIGHT`

```
             && config->content_disposition) {
            /* Our header callback MIGHT set the filename */
            DEBUGASSERT(!outs->filename);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Make`

```

  /* Make sure to return some kind of error if there was a multi problem */
  if(mcode) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Many`

```
        case 408: /* Request Timeout */
        case 429: /* Too Many Requests (RFC6585) */
        case 500: /* Internal Server Error */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Match`

```
             etag_from_file) {
            header = aprintf("If-None-Match: %s", etag_from_file);
            Curl_safefree(etag_from_file);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Modified`

```

        /* new in curl 7.10.7, extended in 7.19.4. Modified to use
           CREATE_DIR_RETRY in 7.49.0 */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `More`

```
#define CURL_CA_CERT_ERRORMSG                                              \
  "More details here: https://curl.se/docs/sslcerts.html\n\n"            ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Most`

```
 * For all others, have to read the entire file in, discarding the contents.
 * Most posted text files will be small, and binary files like zlib archi...
```

[↑ Back to docs](tool_operate_c_docs.md)


## N

### `NULL`

```
      glob_cleanup(state->urls);
      state->urls = NULL;
    }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Never`

```

  *scheme = (char *) (proto? proto: "???");   /* Never match if not found. */
  return result;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `None`

```
             etag_from_file) {
            header = aprintf("If-None-Match: %s", etag_from_file);
            Curl_safefree(etag_from_file);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Note`

```
  if(per->uploadfile && !stdin_upload(per->uploadfile)) {
    /* VMS Note:
     *
```

[↑ Back to docs](tool_operate_c_docs.md)


## O

### `OSes`

```
#ifndef DEBUGBUILD
        /* On most modern OSes, exiting works thoroughly,
           we will clean everything up via exit(), so do not bother with
```

[↑ Back to docs](tool_operate_c_docs.md)

### `O_BINARY`

```

#ifndef O_BINARY
/* since O_BINARY as used in bitmasks, setting it to zero makes it usable in
```

[↑ Back to docs](tool_operate_c_docs.md)

### `O_RDONLY`

```
      case FAB$C_STMCR:
        per->infd = open(per->uploadfile, O_RDONLY | O_BINARY);
        break;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Only`

```
     *
     * Reading binary from files can be a problem... Only FIXED, VAR
     * etc WITHOUT implied CC will work. Others need a \n appended to
```

[↑ Back to docs](tool_operate_c_docs.md)

### `OperationConfig`

```
static CURLcode single_transfer(struct GlobalConfig *global,
                                struct OperationConfig *config,
                         ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Others`

```
     * Reading binary from files can be a problem... Only FIXED, VAR
     * etc WITHOUT implied CC will work. Others need a \n appended to
     * a li...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Our`

```
             && config->content_disposition) {
            /* Our header callback MIGHT set the filename */
            DEBUGASSERT(!outs->filename);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `OutStruct`

```
{
  struct OutStruct *outs = &per->outs;
  CURL *curl = per->curl;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Override`

```
#ifdef HAVE_SETLOCALE
  /* Override locale for number parsing (only) */
  setlocale(LC_ALL, "");
```

[↑ Back to docs](tool_operate_c_docs.md)


## P

### `PARAM_ENGINES_REQUESTED`

```
      /* Check if we were asked to list the SSL engines */
      else if(res == PARAM_ENGINES_REQUESTED)
        tool_list_engines();
```

[↑ Back to docs](tool_operate_c_docs.md)

### `PARAM_HELP_REQUESTED`

```
      /* Check if we were asked for the help */
      if(res == PARAM_HELP_REQUESTED)
        tool_help(global->help_category);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `PARAM_LIBCURL_UNSUPPORTED_PROTOCOL`

```
        tool_list_engines();
      else if(res == PARAM_LIBCURL_UNSUPPORTED_PROTOCOL)
        result = CURLE_UNSUPPORTED_PROTOCOL;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `PARAM_MANUAL_REQUESTED`

```
      /* Check if we were asked for the manual */
      else if(res == PARAM_MANUAL_REQUESTED)
        hugehelp();
```

[↑ Back to docs](tool_operate_c_docs.md)

### `PARAM_OK`

```

          if((PARAM_OK == file2string(&etag_from_file, file)) &&
             etag_from_file) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `PARAM_READ_ERROR`

```
        result = CURLE_UNSUPPORTED_PROTOCOL;
      else if(res == PARAM_READ_ERROR)
        result = CURLE_READ_ERROR;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `PARAM_VERSION_INFO_REQUESTED`

```
      /* Check if we were asked for the version information */
      else if(res == PARAM_VERSION_INFO_REQUESTED)
        tool_version_info();
```

[↑ Back to docs](tool_operate_c_docs.md)

### `PATH`

```
        if(config->capath) {
          result = res_setopt_str(curl, CURLOPT_CAPATH, config->capath);
          if(result == CURLE_NOT_BUILT_IN) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `PIPEWAIT`

```

    /* parallel connect means that we do not set PIPEWAIT since pipewait
       will make libcurl prefer multiplexing */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `PKCS`

```
/*
 * Check if a given string is a PKCS#11 URI
 */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `ParameterError`

```
          char *header = NULL;
          ParameterError pe;

```

[↑ Back to docs](tool_operate_c_docs.md)

### `Parse`

```

  /* Parse .curlrc if necessary */
  if((argc == 1) ||
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Perform`

```

      /* Perform the main operations */
      if(!result) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Problem`

```
      }
      warnf(config->global, "Problem %s. "
            "Will retry in %ld seconds. "
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](tool_operate_c_docs.md)


## R

### `READDATA`

```
         * The circumstances in which it is preferable to enable this
         * behavior, by omitting to set the READFUNCTION & READDATA options,
   ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `READFUNCTION`

```

        /* Note that if CURLOPT_READFUNCTION is fread (the default), then
         * lib/telnet.c will Curl_poll() on the input file descriptor
```

[↑ Back to docs](tool_operate_c_docs.md)

### `RETRY_ALL_ERRORS`

```
      RETRY_NO,
      RETRY_ALL_ERRORS,
      RETRY_TIMEOUT,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `RETRY_CONNREFUSED`

```
      RETRY_TIMEOUT,
      RETRY_CONNREFUSED,
      RETRY_HTTP,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `RETRY_FTP`

```
      RETRY_HTTP,
      RETRY_FTP,
      RETRY_LAST /* not used */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `RETRY_HTTP`

```
      RETRY_CONNREFUSED,
      RETRY_HTTP,
      RETRY_FTP,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `RETRY_LAST`

```
      RETRY_FTP,
      RETRY_LAST /* not used */
    } retry = RETRY_NO;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `RETRY_NO`

```
    enum {
      RETRY_NO,
      RETRY_ALL_ERRORS,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `RETRY_SLEEP_DEFAULT`

```
        per->retry_sleep_default = (config->retry_delay) ?
          config->retry_delay*1000L : RETRY_SLEEP_DEFAULT; /* ms */
        per->retry_rema...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `RETRY_SLEEP_MAX`

```
        per->retry_sleep *= 2;
        if(per->retry_sleep > RETRY_SLEEP_MAX)
          per->retry_sleep = RETRY_SLEEP_MAX;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `RETRY_TIMEOUT`

```
      RETRY_ALL_ERRORS,
      RETRY_TIMEOUT,
      RETRY_CONNREFUSED,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `RFC6585`

```
        case 408: /* Request Timeout */
        case 429: /* Too Many Requests (RFC6585) */
        case 500: /* Internal Server Error */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Reading`

```
     *
     * Reading binary from files can be a problem... Only FIXED, VAR
     * etc WITHOUT implied CC will work. Others need a \n appended to
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Remote`

```
            if(!*per->outfile && !config->content_disposition) {
              errorf(global, "Remote filename has no length");
              result =...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Remove`

```

/* Remove the specified transfer from the list (and free it), return the next
   in line */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Removed`

```
        if(!unlink(outs->filename))
          notef(global, "Removed output file: %s", outs->filename);
        else
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Request`

```
        switch(response) {
        case 408: /* Request Timeout */
        case 429: /* Too Many Requests (RFC6585) */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Requests`

```
        case 408: /* Request Timeout */
        case 429: /* Too Many Requests (RFC6585) */
        case 500: /* Internal Server Error */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Reset`

```

  /* Reset the global config variables */
  global->noprogress = orig_noprogress;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Retry`

```
               (seconds + retry_after > config->retry_maxtime)) {
              warnf(config->global, "The Retry-After: time would "
                 ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Return`

```
/*
 * Return the protocol token for the scheme used in the given URL
 */
```

[↑ Back to docs](tool_operate_c_docs.md)


## S

### `SEEK_END`

```
           just truncated the file in a large file-safe way */
        rc = fseek(outs->stream, 0, SEEK_END);
#else
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SEEK_SET`

```
           most of those will have ftruncate. */
        rc = fseek(outs->stream, (long)outs->init, SEEK_SET);
#endif
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SOL_IP`

```

#ifndef SOL_IP
#  define SOL_IP IPPROTO_IP
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SOL_SOCKET`

```
    int priority = (int)config->vlan_priority;
    if(setsockopt(curlfd, SOL_SOCKET, SO_PRIORITY,
      (void *)&priority, sizeof(priority)) != 0) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SO_PRIORITY`

```

#if defined(IP_TOS) || defined(IPV6_TCLASS) || defined(SO_PRIORITY)
static int sockopt_callback(void *clientp, curl_socket_t curlfd,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SSH`

```
        if(use_proto == proto_scp || use_proto == proto_sftp) {
          /* SSH and SSL private key uses same command-line option */
          /* new...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SSL`

```
        if(use_proto == proto_scp || use_proto == proto_sftp) {
          /* SSH and SSL private key uses same command-line option */
          /* new...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SSL_CERT_DIR`

```
                  capath_from_env?
                  "SSL_CERT_DIR environment variable":"--capath");
          }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SSL_CERT_FILE`

```
        }
        env = curl_getenv("SSL_CERT_FILE");
        if(env) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `STDIN_FILENO`

```
        close(per->infd);
        per->infd = STDIN_FILENO;
      }
```

[↑ Back to docs](tool_operate_c_docs.md)

### `STREAM_LF`

```
 * Most posted text files will be small, and binary files like zlib archives
 * and CD/DVD images should be either a STREAM_LF format or a fixed forma...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `S_ISREG`

```
    /* we ignore file size for char/block devices, sockets, etc. */
    if(S_ISREG(fileinfo.st_mode))
      uploadfilesize = fileinfo.st_size;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Save`

```
{
  /* Save the values of noprogress and isatty to restore them later on */
  bool orig_noprogress = global->noprogress;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Schannel`

```

    /* With the addition of CAINFO support for Schannel, this search could find
     * a certificate bundle that was previously ignored. To maintain ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SearchPath`

```
   * 1: look at the environment variable CURL_CA_BUNDLE for a path
   * 2: if #1 is not found, use the windows API function SearchPath()
   *    to fi...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `See`

```
        /* For the time being if --proxy-capath is not set then we use the
           --capath value for it, if any. See #1257 */
        if(config->p...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Server`

```
        case 429: /* Too Many Requests (RFC6585) */
        case 500: /* Internal Server Error */
        case 502: /* Bad Gateway */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Service`

```
        case 502: /* Bad Gateway */
        case 503: /* Service Unavailable */
        case 504: /* Gateway Timeout */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Set`

```
      warnf(config->global,
            "Setting type of service to %d failed with errno %d: %s;\n",
            tos, error, strerror(error));
```

[↑ Back to docs](tool_operate_c_docs.md)

### `SetHTTPrequest`

```
        config->postfields = NULL;
        if(SetHTTPrequest(config,
                          (config->no_body?HTTPREQ_HEAD:HTTPREQ_GET),
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Setting`

```
      warnf(config->global,
            "Setting type of service to %d failed with errno %d: %s;\n",
            tos, error, strerror(error));
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Since`

```
            /*
             * Since every transfer has its own file handle for dumping
             * the headers, we need to open it in append mode, ...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Single`

```

        /* Single header file for all URLs */
        if(config->headerfile) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Skip`

```
      else
        warnf(global, "Skipping removal; not a regular file: %s",
              outs->filename);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Skipping`

```
      else
        warnf(global, "Skipping removal; not a regular file: %s",
              outs->filename);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Stat`

```
     *
     * - Stat gives a size but this is UNRELIABLE in VMS. E.g.
     * a fixed file with implied CC needs to have a byte added for every
```

[↑ Back to docs](tool_operate_c_docs.md)

### `State`

```
  if(config) {
    struct State *state = &config->state;
    if(state->urls) {
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](tool_operate_c_docs.md)


## T

### `TEXT`

```
          /* open file for reading: */
          FILE *file = fopen(config->etag_compare_file, FOPEN_READTEXT);
          if(!file && !config->etag_sa...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `TODO`

```
           *
           * TODO: similar action for the upload case. We might need
           * to start over reading from a previous point if we have
```

[↑ Back to docs](tool_operate_c_docs.md)

### `TRACE_NONE`

```

        if(global->tracetype != TRACE_NONE) {
          my_setopt(curl, CURLOPT_DEBUGFUNCTION, tool_debug_cb);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `TRUE`

```
    /* critical error */
    return TRUE;
  default:
```

[↑ Back to docs](tool_operate_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Throwing`

```
        notef(config->global,
              "Throwing away %"  CURL_FORMAT_CURL_OFF_T " bytes",
              outs->bytes);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Time`

```
        switch(response) {
        case 408: /* Request Timeout */
        case 429: /* Too Many Requests (RFC6585) */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Timeout`

```
        switch(response) {
        case 408: /* Request Timeout */
        case 429: /* Too Many Requests (RFC6585) */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Too`

```
        case 408: /* Request Timeout */
        case 429: /* Too Many Requests (RFC6585) */
        case 500: /* Internal Server Error */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Transfer`

```
            msnprintf(ended->errorbuffer, CURL_ERROR_SIZE,
                      "Transfer aborted due to critical error "
                      "in a...
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Type`

```
            errorf(config->global,
                  "Type of service is not supported in this build.");
            result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](tool_operate_c_docs.md)


## U

### `UNRELIABLE`

```
     *
     * - Stat gives a size but this is UNRELIABLE in VMS. E.g.
     * a fixed file with implied CC needs to have a byte added for every
```

[↑ Back to docs](tool_operate_c_docs.md)

### `URI`

```
/*
 * Check if a given string is a PKCS#11 URI
 */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `URL`

```

#define ENABLE_CURLX_PRINTF
/* use our own printf() functions */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `URLGlob`

```
    char *infiles; /* might be a glob pattern */
    struct URLGlob *inglob = state->inglob;
    urlnode = config->state.urlnode;
```

[↑ Back to docs](tool_operate_c_docs.md)

### `URLs`

```
    if(state->urls) {
      /* Free list of remaining URLs */
      glob_cleanup(state->urls);
```

[↑ Back to docs](tool_operate_c_docs.md)

### `USE_ECH`

```

#ifdef USE_ECH
        /* only if enabled in configure */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `UTF`

```
#ifdef _WIN32
  /* Discard incomplete UTF-8 sequence buffered from body */
  if(outs->utf8seq[0])
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Unavailable`

```
        case 502: /* Bad Gateway */
        case 503: /* Service Unavailable */
        case 504: /* Gateway Timeout */
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Unless`

```
    if(!config->globoff && infiles && !inglob) {
      /* Unless explicitly shut off */
      result = glob_url(&inglob, infiles, &state->infilenum,
```

[↑ Back to docs](tool_operate_c_docs.md)

### `Use`

```
      if(!httpgetfields) {
        /* Use the postfields data for an HTTP get */
        httpgetfields = state->httpgetfields = config->postfields;
```

[↑ Back to docs](tool_operate_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
