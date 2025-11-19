# Keywords Index: setopt.c

**Source:** `third_party/curl/lib/setopt.c`
**Total Keywords:** 500

---


## A

### `ALL`

```
     * Set the behavior of POST when redirecting
     * CURL_REDIR_GET_ALL - POST is changed to GET after 301 and 302
     * CURL_REDIR_POST_301 - POS...
```

[↑ Back to docs](setopt_c_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](setopt_c_docs.md)

### `API`

```

#ifndef CURL_DISABLE_FORM_API
  case CURLOPT_HTTPPOST:
```

[↑ Back to docs](setopt_c_docs.md)

### `ASCII`

```
    /*
     * This option was previously named 'FTPASCII'. Renamed to work with
     * more protocols than merely FTP.
```

[↑ Back to docs](setopt_c_docs.md)

### `Accept`

```
    /*
     * String to use at the value of Accept-Encoding header.
     *
```

[↑ Back to docs](setopt_c_docs.md)

### `Activate`

```
      /*
       * Activate the cookie parser. This may or may not already
       * have been made.
```

[↑ Back to docs](setopt_c_docs.md)

### `Agent`

```
    /*
     * String to use in the HTTP User-Agent field
     */
```

[↑ Back to docs](setopt_c_docs.md)

### `Allocate`

```
      else {
        /* Allocate even when size == 0. This satisfies the need of possible
           later address compare to detect the COPYPOSTFIELD...
```

[↑ Back to docs](setopt_c_docs.md)

### `Authentication`

```
    /*
     * Set HTTP Authentication type BITMASK.
     */
```

[↑ Back to docs](setopt_c_docs.md)

### `Authorization`

```
  case CURLOPT_SASL_AUTHZID:
    /* Authorization identity (identity to act as) */
    result = Curl_setstropt(&data->set.str[STRING_SASL_AUTHZID],
```

[↑ Back to docs](setopt_c_docs.md)


## B

### `BINARY`

```
     *
     * Transfer using ASCII (instead of BINARY).
     */
```

[↑ Back to docs](setopt_c_docs.md)

### `BITMASK`

```
    /*
     * Set HTTP Authentication type BITMASK.
     */
```

[↑ Back to docs](setopt_c_docs.md)

### `BLOB_CAINFO`

```
    if(Curl_ssl_supports(data, SSLSUPP_CAINFO_BLOB)) {
      result = Curl_setblobopt(&data->set.blobs[BLOB_CAINFO],
                               va...
```

[↑ Back to docs](setopt_c_docs.md)

### `BLOB_CAINFO_PROXY`

```
    if(Curl_ssl_supports(data, SSLSUPP_CAINFO_BLOB)) {
      result = Curl_setblobopt(&data->set.blobs[BLOB_CAINFO_PROXY],
                           ...
```

[↑ Back to docs](setopt_c_docs.md)

### `BLOB_CERT`

```
     */
    result = Curl_setblobopt(&data->set.blobs[BLOB_CERT],
                             va_arg(param, struct curl_blob *));
```

[↑ Back to docs](setopt_c_docs.md)

### `BLOB_CERT_PROXY`

```
     */
    result = Curl_setblobopt(&data->set.blobs[BLOB_CERT_PROXY],
                             va_arg(param, struct curl_blob *));
```

[↑ Back to docs](setopt_c_docs.md)

### `BLOB_KEY`

```
     */
    result = Curl_setblobopt(&data->set.blobs[BLOB_KEY],
                             va_arg(param, struct curl_blob *));
```

[↑ Back to docs](setopt_c_docs.md)

### `BLOB_KEY_PROXY`

```
     */
    result = Curl_setblobopt(&data->set.blobs[BLOB_KEY_PROXY],
                             va_arg(param, struct curl_blob *));
```

[↑ Back to docs](setopt_c_docs.md)

### `BLOB_SSL_ISSUERCERT`

```
     */
    result = Curl_setblobopt(&data->set.blobs[BLOB_SSL_ISSUERCERT],
                             va_arg(param, struct curl_blob *));
```

[↑ Back to docs](setopt_c_docs.md)

### `BLOB_SSL_ISSUERCERT_PROXY`

```
     */
    result = Curl_setblobopt(&data->set.blobs[BLOB_SSL_ISSUERCERT_PROXY],
                             va_arg(param, struct curl_blob *));
```

[↑ Back to docs](setopt_c_docs.md)

### `Basic`

```
    /*
     * Basic been set by default it need to be unset here
     */
```

[↑ Back to docs](setopt_c_docs.md)

### `Blob`

```
    /*
     * Blob that holds file content of the SSL certificate to use
     */
```

[↑ Back to docs](setopt_c_docs.md)


## C

### `CLA_CFG`

```
    }
    /* set tls_ech flag value, preserving CLA_CFG bit */
    if(plen == 5 && !strcmp(argptr, "false"))
```

[↑ Back to docs](setopt_c_docs.md)

### `CONNECT_DATA_IDEMPOTENT`

```
  case CURLOPT_TCP_FASTOPEN:
#if defined(CONNECT_DATA_IDEMPOTENT) || defined(MSG_FASTOPEN) || \
   defined(TCP_FASTOPEN_CONNECT)
```

[↑ Back to docs](setopt_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](setopt_c_docs.md)

### `COPYPOSTFIELDS`

```
#if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_MQTT)
  case CURLOPT_COPYPOSTFIELDS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CRL`

```
    break;
  case CURLOPT_CRLF:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CRLF`

```
    break;
  case CURLOPT_CRLF:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CSEQ`

```

  case CURLOPT_RTSP_CLIENT_CSEQ:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLAUTH_AWS_SIGV4`

```
    if(data->set.str[STRING_AWS_SIGV4])
      data->set.httpauth = CURLAUTH_AWS_SIGV4;
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLAUTH_BASIC`

```
    data->set.socks5auth = (unsigned char)va_arg(param, unsigned long);
    if(data->set.socks5auth & ~(CURLAUTH_BASIC | CURLAUTH_GSSAPI))
      resul...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLAUTH_DIGEST`

```
       rest we need to handle it as normal DIGEST */
    data->state.authhost.iestyle = !!(auth & CURLAUTH_DIGEST_IE);

```

[↑ Back to docs](setopt_c_docs.md)

### `CURLAUTH_DIGEST_IE`

```
       rest we need to handle it as normal DIGEST */
    data->state.authhost.iestyle = !!(auth & CURLAUTH_DIGEST_IE);

```

[↑ Back to docs](setopt_c_docs.md)

### `CURLAUTH_GSSAPI`

```
    data->set.socks5auth = (unsigned char)va_arg(param, unsigned long);
    if(data->set.socks5auth & ~(CURLAUTH_BASIC | CURLAUTH_GSSAPI))
      resul...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLAUTH_NEGOTIATE`

```
#ifndef USE_SPNEGO
    auth &= ~CURLAUTH_NEGOTIATE; /* no Negotiate (SPNEGO) auth without
                                    GSS-API or SSPI */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLAUTH_NONE`

```

    if(auth == CURLAUTH_NONE) {
      data->set.httpauth = auth;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLAUTH_NTLM`

```
#ifndef USE_NTLM
    auth &= ~CURLAUTH_NTLM;    /* no NTLM support */
#endif
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLAUTH_ONLY`

```

    /* check if any auth bit lower than CURLAUTH_ONLY is still set */
    bitcheck = 0;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLECH_CLA_CFG`

```
      data->set.tls_ech = CURLECH_DISABLE
                          | (data->set.tls_ech & CURLECH_CLA_CFG);
    else if(plen == 6 && !strcmp(argptr, ...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLECH_DISABLE`

```
    if(!argptr) {
      data->set.tls_ech = CURLECH_DISABLE;
      result = CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLECH_ENABLE`

```
    else if(plen == 4 && !strcmp(argptr, "true"))
      data->set.tls_ech = CURLECH_ENABLE
                          | (data->set.tls_ech & CURLECH_CL...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLECH_GREASE`

```
    else if(plen == 6 && !strcmp(argptr, "grease"))
      data->set.tls_ech = CURLECH_GREASE
                          | (data->set.tls_ech & CURLECH_...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLECH_HARD`

```
    else if(plen == 4 && !strcmp(argptr, "hard"))
      data->set.tls_ech = CURLECH_HARD
                          | (data->set.tls_ech & CURLECH_CLA_...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    if(strlen(s) > CURL_MAX_INPUT_LENGTH)
      return CURLE_BAD_FUNCTION_ARGUMENT;

```

[↑ Back to docs](setopt_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
    else
      return CURLE_NOT_BUILT_IN;
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLE_OK`

```
  /* Release the previous storage at `charp' and replace by a dynamic storage
     copy of `s'. Return CURLE_OK or CURLE_OUT_OF_MEMORY. */

```

[↑ Back to docs](setopt_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  /* Release the previous storage at `charp' and replace by a dynamic storage
     copy of `s'. Return CURLE_OK or CURLE_OUT_OF_MEMORY. */

```

[↑ Back to docs](setopt_c_docs.md)

### `CURLE_UNKNOWN_OPTION`

```
    /* unknown tag and its companion, just ignore: */
    result = CURLE_UNKNOWN_OPTION;
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLE_UNSUPPORTED_PROTOCOL`

```
      if(!h)
        return CURLE_UNSUPPORTED_PROTOCOL;

```

[↑ Back to docs](setopt_c_docs.md)

### `CURLFTPAUTH_DEFAULT`

```
    arg = va_arg(param, long);
    if((arg < CURLFTPAUTH_DEFAULT) || (arg >= CURLFTPAUTH_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLFTPAUTH_LAST`

```
    arg = va_arg(param, long);
    if((arg < CURLFTPAUTH_DEFAULT) || (arg >= CURLFTPAUTH_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLFTPMETHOD_DEFAULT`

```
    arg = va_arg(param, long);
    if((arg < CURLFTPMETHOD_DEFAULT) || (arg >= CURLFTPMETHOD_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLFTPMETHOD_LAST`

```
    arg = va_arg(param, long);
    if((arg < CURLFTPMETHOD_DEFAULT) || (arg >= CURLFTPMETHOD_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLFTPSSL_CCC_LAST`

```
    arg = va_arg(param, long);
    if((arg < CURLFTPSSL_CCC_NONE) || (arg >= CURLFTPSSL_CCC_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLFTPSSL_CCC_NONE`

```
    arg = va_arg(param, long);
    if((arg < CURLFTPSSL_CCC_NONE) || (arg >= CURLFTPSSL_CCC_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLFTP_CREATE_DIR_NONE`

```
    /* reserve other values for future use */
    if((arg < CURLFTP_CREATE_DIR_NONE) ||
       (arg > CURLFTP_CREATE_DIR_RETRY))
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLFTP_CREATE_DIR_RETRY`

```
    if((arg < CURLFTP_CREATE_DIR_NONE) ||
       (arg > CURLFTP_CREATE_DIR_RETRY))
      result = CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLGSSAPI_DELEGATION_FLAG`

```
    data->set.gssapi_delegation = (unsigned char)uarg&
      (CURLGSSAPI_DELEGATION_POLICY_FLAG|CURLGSSAPI_DELEGATION_FLAG);
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLGSSAPI_DELEGATION_POLICY_FLAG`

```
    data->set.gssapi_delegation = (unsigned char)uarg&
      (CURLGSSAPI_DELEGATION_POLICY_FLAG|CURLGSSAPI_DELEGATION_FLAG);
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLHEADER_SEPARATE`

```
    arg = va_arg(param, long);
    data->set.sep_headers = !!(arg & CURLHEADER_SEPARATE);
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLHSTS_ENABLE`

```
    arg = va_arg(param, long);
    if(arg & CURLHSTS_ENABLE) {
      if(!data->hsts) {
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLMIMEOPT_FORMESCAPE`

```
    arg = va_arg(param, long);
    data->set.mime_formescape = !!(arg & CURLMIMEOPT_FORMESCAPE);
  break;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_ABSTRACT_UNIX_SOCKET`

```
    break;
  case CURLOPT_ABSTRACT_UNIX_SOCKET:
    data->set.abstract_unix_socket = TRUE;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_ACCEPTTIMEOUT_MS`

```
#ifndef CURL_DISABLE_FTP
  case CURLOPT_ACCEPTTIMEOUT_MS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_ACCEPT_ENCODING`

```

  case CURLOPT_ACCEPT_ENCODING:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_ADDRESS_SCOPE`

```
#ifdef USE_IPV6
  case CURLOPT_ADDRESS_SCOPE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_ALTSVC`

```
#ifndef CURL_DISABLE_ALTSVC
  case CURLOPT_ALTSVC:
    if(!data->asi) {
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_ALTSVC_CTRL`

```
    break;
  case CURLOPT_ALTSVC_CTRL:
    if(!data->asi) {
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_APPEND`

```
#endif
  case CURLOPT_APPEND:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_AUTOREFERER`

```
#ifndef CURL_DISABLE_HTTP
  case CURLOPT_AUTOREFERER:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_AWS_SIGV4`

```
#if !defined(CURL_DISABLE_AWS)
  case CURLOPT_AWS_SIGV4:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_BUFFERSIZE`

```
#endif
  case CURLOPT_BUFFERSIZE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CAINFO`

```
#endif
  case CURLOPT_CAINFO:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CAINFO_BLOB`

```
    break;
  case CURLOPT_CAINFO_BLOB:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CAPATH`

```
#endif
  case CURLOPT_CAPATH:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CA_CACHE_TIMEOUT`

```
    break;
  case CURLOPT_CA_CACHE_TIMEOUT:
    if(Curl_ssl_supports(data, SSLSUPP_CA_CACHE)) {
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CERTINFO`

```
    break;
  case CURLOPT_CERTINFO:
#ifdef USE_SSL
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CHUNK_BGN_FUNCTION`

```
    break;
  case CURLOPT_CHUNK_BGN_FUNCTION:
    data->set.chunk_bgn = va_arg(param, curl_chunk_bgn_callback);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CHUNK_DATA`

```
    break;
  case CURLOPT_CHUNK_DATA:
    data->set.wildcardptr = va_arg(param, void *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CHUNK_END_FUNCTION`

```
    break;
  case CURLOPT_CHUNK_END_FUNCTION:
    data->set.chunk_end = va_arg(param, curl_chunk_end_callback);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CLOSESOCKETDATA`

```

  case CURLOPT_CLOSESOCKETDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CLOSESOCKETFUNCTION`

```

  case CURLOPT_CLOSESOCKETFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CONNECTTIMEOUT`

```

  case CURLOPT_CONNECTTIMEOUT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CONNECTTIMEOUT_MS`

```

  case CURLOPT_CONNECTTIMEOUT_MS:
    uarg = va_arg(param, unsigned long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CONNECT_ONLY`

```

  case CURLOPT_CONNECT_ONLY:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CONNECT_TO`

```
  }
  case CURLOPT_CONNECT_TO:
    data->set.connect_to = va_arg(param, struct curl_slist *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_COOKIE`

```
#if !defined(CURL_DISABLE_COOKIES)
  case CURLOPT_COOKIE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_COOKIEFILE`

```

  case CURLOPT_COOKIEFILE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_COOKIEJAR`

```

  case CURLOPT_COOKIEJAR:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_COOKIELIST`

```

  case CURLOPT_COOKIELIST:
    argptr = va_arg(param, char *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_COOKIESESSION`

```

  case CURLOPT_COOKIESESSION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_COPYPOSTFIELDS`

```
#if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_MQTT)
  case CURLOPT_COPYPOSTFIELDS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CRLF`

```
    break;
  case CURLOPT_CRLF:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CRLFILE`

```
#endif
  case CURLOPT_CRLFILE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CURLU`

```
    break;
  case CURLOPT_CURLU:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_CUSTOMREQUEST`

```

  case CURLOPT_CUSTOMREQUEST:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DEBUGDATA`

```
    break;
  case CURLOPT_DEBUGDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DEBUGFUNCTION`

```
    break;
  case CURLOPT_DEBUGFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DEFAULT_PROTOCOL`

```

  case CURLOPT_DEFAULT_PROTOCOL:
    /* Set the protocol to use when the URL does not include any protocol */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DIRLISTONLY`

```
#ifdef CURL_LIST_ONLY_PROTOCOL
  case CURLOPT_DIRLISTONLY:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DISALLOW_USERNAME_IN_URL`

```
#endif
  case CURLOPT_DISALLOW_USERNAME_IN_URL:
    data->set.disallow_username_in_url = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DNS_CACHE_TIMEOUT`

```
  switch(option) {
  case CURLOPT_DNS_CACHE_TIMEOUT:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DNS_INTERFACE`

```
    break;
  case CURLOPT_DNS_INTERFACE:
    result = Curl_setstropt(&data->set.str[STRING_DNS_INTERFACE],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DNS_LOCAL_IP4`

```
    break;
  case CURLOPT_DNS_LOCAL_IP4:
    result = Curl_setstropt(&data->set.str[STRING_DNS_LOCAL_IP4],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DNS_LOCAL_IP6`

```
    break;
  case CURLOPT_DNS_LOCAL_IP6:
    result = Curl_setstropt(&data->set.str[STRING_DNS_LOCAL_IP6],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DNS_SERVERS`

```
#ifdef USE_ARES
  case CURLOPT_DNS_SERVERS:
    result = Curl_setstropt(&data->set.str[STRING_DNS_SERVERS],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DNS_SHUFFLE_ADDRESSES`

```
#ifndef CURL_DISABLE_SHUFFLE_DNS
  case CURLOPT_DNS_SHUFFLE_ADDRESSES:
    data->set.dns_shuffle_addresses = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DNS_USE_GLOBAL_CACHE`

```
    break;
  case CURLOPT_DNS_USE_GLOBAL_CACHE:
    /* deprecated */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DOH_SSL_VERIFYHOST`

```
#ifndef CURL_DISABLE_DOH
  case CURLOPT_DOH_SSL_VERIFYHOST:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DOH_SSL_VERIFYPEER`

```
#ifndef CURL_DISABLE_DOH
  case CURLOPT_DOH_SSL_VERIFYPEER:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DOH_SSL_VERIFYSTATUS`

```
#ifndef CURL_DISABLE_DOH
  case CURLOPT_DOH_SSL_VERIFYSTATUS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_DOH_URL`

```
#ifndef CURL_DISABLE_DOH
  case CURLOPT_DOH_URL:
    result = Curl_setstropt(&data->set.str[STRING_DOH],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_ECH`

```
#ifdef USE_ECH
  case CURLOPT_ECH: {
    size_t plen = 0;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_EGDSOCKET`

```
    break;
  case CURLOPT_EGDSOCKET:
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_ERRORBUFFER`

```
    break;
  case CURLOPT_ERRORBUFFER:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_EXPECT_100_TIMEOUT_MS`

```

  case CURLOPT_EXPECT_100_TIMEOUT_MS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FAILONERROR`

```
    break;
  case CURLOPT_FAILONERROR:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FILETIME`

```
    break;
  case CURLOPT_FILETIME:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FNMATCH_DATA`

```
    break;
  case CURLOPT_FNMATCH_DATA:
    data->set.fnmatch_data = va_arg(param, void *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FNMATCH_FUNCTION`

```
    break;
  case CURLOPT_FNMATCH_FUNCTION:
    data->set.fnmatch = va_arg(param, curl_fnmatch_callback);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FOLLOWLOCATION`

```

  case CURLOPT_FOLLOWLOCATION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FORBID_REUSE`

```
    break;
  case CURLOPT_FORBID_REUSE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FRESH_CONNECT`

```
    break;
  case CURLOPT_FRESH_CONNECT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTPPORT`

```
    break;
  case CURLOPT_FTPPORT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTPSSLAUTH`

```

  case CURLOPT_FTPSSLAUTH:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTP_ACCOUNT`

```

  case CURLOPT_FTP_ACCOUNT:
    result = Curl_setstropt(&data->set.str[STRING_FTP_ACCOUNT],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTP_ALTERNATIVE_TO_USER`

```

  case CURLOPT_FTP_ALTERNATIVE_TO_USER:
    result = Curl_setstropt(&data->set.str[STRING_FTP_ALTERNATIVE_TO_USER],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTP_CREATE_MISSING_DIRS`

```
#if !defined(CURL_DISABLE_FTP) || defined(USE_SSH)
  case CURLOPT_FTP_CREATE_MISSING_DIRS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTP_FILEMETHOD`

```
#ifndef CURL_DISABLE_FTP
  case CURLOPT_FTP_FILEMETHOD:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTP_SKIP_PASV_IP`

```

  case CURLOPT_FTP_SKIP_PASV_IP:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTP_SSL_CCC`

```

  case CURLOPT_FTP_SSL_CCC:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTP_USE_EPRT`

```

  case CURLOPT_FTP_USE_EPRT:
    data->set.ftp_use_eprt = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTP_USE_EPSV`

```

  case CURLOPT_FTP_USE_EPSV:
    data->set.ftp_use_epsv = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_FTP_USE_PRET`

```

  case CURLOPT_FTP_USE_PRET:
    data->set.ftp_use_pret = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_GSSAPI_DELEGATION`

```
#endif
  case CURLOPT_GSSAPI_DELEGATION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HAPPY_EYEBALLS_TIMEOUT_MS`

```
    break;
  case CURLOPT_HAPPY_EYEBALLS_TIMEOUT_MS:
    uarg = va_arg(param, unsigned long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HAPROXYPROTOCOL`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_HAPROXYPROTOCOL:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HAPROXY_CLIENT_IP`

```
    break;
  case CURLOPT_HAPROXY_CLIENT_IP:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HEADER`

```
    break;
  case CURLOPT_HEADER:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HEADERDATA`

```

  case CURLOPT_HEADERDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HEADERFUNCTION`

```
    break;
  case CURLOPT_HEADERFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HEADEROPT`

```
#endif
  case CURLOPT_HEADEROPT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HSTS`

```
#ifndef CURL_DISABLE_HSTS
  case CURLOPT_HSTSREADFUNCTION:
    data->set.hsts_read = va_arg(param, curl_hstsread_callback);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HSTSREADDATA`

```
    break;
  case CURLOPT_HSTSREADDATA:
    data->set.hsts_read_userp = va_arg(param, void *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HSTSREADFUNCTION`

```
#ifndef CURL_DISABLE_HSTS
  case CURLOPT_HSTSREADFUNCTION:
    data->set.hsts_read = va_arg(param, curl_hstsread_callback);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HSTSWRITEDATA`

```
    break;
  case CURLOPT_HSTSWRITEDATA:
    data->set.hsts_write_userp = va_arg(param, void *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HSTSWRITEFUNCTION`

```
    break;
  case CURLOPT_HSTSWRITEFUNCTION:
    data->set.hsts_write = va_arg(param, curl_hstswrite_callback);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HSTS_CTRL`

```
  }
  case CURLOPT_HSTS_CTRL:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HTTP09_ALLOWED`

```

  case CURLOPT_HTTP09_ALLOWED:
    arg = (long)va_arg(param, unsigned long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HTTP200ALIASES`

```

  case CURLOPT_HTTP200ALIASES:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HTTPAUTH`

```

  case CURLOPT_HTTPAUTH:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HTTPGET`

```

  case CURLOPT_HTTPGET:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HTTPHEADER`

```
     *
     * Since CURLOPT_HTTPHEADER was the only way to set HTTP headers for a
     * long time we remain doing it this way until CURLOPT_PROXYHEAD...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HTTPPOST`

```
#ifndef CURL_DISABLE_FORM_API
  case CURLOPT_HTTPPOST:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HTTPPROXYTUNNEL`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_HTTPPROXYTUNNEL:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HTTP_CONTENT_DECODING`

```

  case CURLOPT_HTTP_CONTENT_DECODING:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HTTP_TRANSFER_DECODING`

```

  case CURLOPT_HTTP_TRANSFER_DECODING:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_HTTP_VERSION`

```

  case CURLOPT_HTTP_VERSION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_IGNORE_CONTENT_LENGTH`

```

  case CURLOPT_IGNORE_CONTENT_LENGTH:
    data->set.ignorecl = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_INFILESIZE`

```
    break;
  case CURLOPT_INFILESIZE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_INFILESIZE_LARGE`

```
    break;
  case CURLOPT_INFILESIZE_LARGE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_INTERFACE`

```
#endif
  case CURLOPT_INTERFACE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_INTERLEAVEDATA`

```

  case CURLOPT_INTERLEAVEDATA:
    data->set.rtp_out = va_arg(param, void *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_INTERLEAVEFUNCTION`

```
    break;
  case CURLOPT_INTERLEAVEFUNCTION:
    /* Set the user defined RTP write function */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_IOCTLDATA`

```
    break;
  case CURLOPT_IOCTLDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_IOCTLFUNCTION`

```
    break;
  case CURLOPT_IOCTLFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_IPRESOLVE`

```
#endif
  case CURLOPT_IPRESOLVE:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_ISSUERCERT`

```
#endif
  case CURLOPT_ISSUERCERT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_ISSUERCERT_BLOB`

```
    break;
  case CURLOPT_ISSUERCERT_BLOB:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_KEEP_SENDING_ON_ERROR`

```
    break;
  case CURLOPT_KEEP_SENDING_ON_ERROR:
    data->set.http_keep_sending_on_error = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_KEYPASSWD`

```
#endif
  case CURLOPT_KEYPASSWD:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_KRBLEVEL`

```
#ifdef HAVE_GSSAPI
  case CURLOPT_KRBLEVEL:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_LOCALPORT`

```
#ifndef CURL_DISABLE_BINDLOCAL
  case CURLOPT_LOCALPORT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_LOCALPORTRANGE`

```
    break;
  case CURLOPT_LOCALPORTRANGE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_LOGIN_OPTIONS`

```

  case CURLOPT_LOGIN_OPTIONS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_LOW_SPEED_LIMIT`

```
    break;
  case CURLOPT_LOW_SPEED_LIMIT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_LOW_SPEED_TIME`

```
     * The low speed limit that if transfers are below this for
     * CURLOPT_LOW_SPEED_TIME, the transfer is aborted.
     */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAIL_AUTH`

```

  case CURLOPT_MAIL_AUTH:
    /* Set the SMTP auth originator */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAIL_FROM`

```
#ifndef CURL_DISABLE_SMTP
  case CURLOPT_MAIL_FROM:
    /* Set the SMTP mail originator */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAIL_RCPT`

```

  case CURLOPT_MAIL_RCPT:
    /* Set the list of mail recipients */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAIL_RCPT_ALLOWFAILS`

```
    break;
  case CURLOPT_MAIL_RCPT_ALLOWFAILS:
    /* allow RCPT TO command to fail for some recipients */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAXAGE_CONN`

```
    break;
  case CURLOPT_MAXAGE_CONN:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAXCONNECTS`

```
    break;
  case CURLOPT_MAXCONNECTS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAXFILESIZE`

```

  case CURLOPT_MAXFILESIZE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAXFILESIZE_LARGE`

```

  case CURLOPT_MAXFILESIZE_LARGE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAXLIFETIME_CONN`

```
    break;
  case CURLOPT_MAXLIFETIME_CONN:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAXREDIRS`

```

  case CURLOPT_MAXREDIRS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAX_RECV_SPEED_LARGE`

```
    break;
  case CURLOPT_MAX_RECV_SPEED_LARGE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MAX_SEND_SPEED_LARGE`

```
    break;
  case CURLOPT_MAX_SEND_SPEED_LARGE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MIMEPOST`

```
# ifndef CURL_DISABLE_MIME
  case CURLOPT_MIMEPOST:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_MIME_OPTIONS`

```

  case CURLOPT_MIME_OPTIONS:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_NETRC`

```
#ifndef CURL_DISABLE_NETRC
  case CURLOPT_NETRC:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_NETRC_FILE`

```
    break;
  case CURLOPT_NETRC_FILE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_NEW_DIRECTORY_PERMS`

```
#ifdef USE_SSH
  case CURLOPT_NEW_DIRECTORY_PERMS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_NEW_FILE_PERMS`

```
#if !defined(CURL_DISABLE_FTP) || defined(USE_SSH)
  case CURLOPT_NEW_FILE_PERMS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_NOBODY`

```
    break;
  case CURLOPT_NOBODY:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_NOPROGRESS`

```
    break;
  case CURLOPT_NOPROGRESS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_NOPROXY`

```
    break;
  case CURLOPT_NOPROXY:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_NOSIGNAL`

```

  case CURLOPT_NOSIGNAL:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_OPENSOCKETDATA`

```

  case CURLOPT_OPENSOCKETDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_OPENSOCKETFUNCTION`

```

  case CURLOPT_OPENSOCKETFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PASSWORD`

```
    break;
  case CURLOPT_PASSWORD:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PATH_AS_IS`

```

  case CURLOPT_PATH_AS_IS:
    data->set.path_as_is = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PINNEDPUBLICKEY`

```
    break;
  case CURLOPT_PINNEDPUBLICKEY:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PIPEWAIT`

```
    break;
  case CURLOPT_PIPEWAIT:
    data->set.pipewait = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PORT`

```
    break;
  case CURLOPT_PORT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_POST`

```
     * A string with POST data. Makes curl HTTP POST. Even if it is NULL.
     * If needed, CURLOPT_POSTFIELDSIZE must have been set prior to
     *  ...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_POSTFIELDS`

```
     * A string with POST data. Makes curl HTTP POST. Even if it is NULL.
     * If needed, CURLOPT_POSTFIELDSIZE must have been set prior to
     *  ...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_POSTFIELDSIZE`

```
     * A string with POST data. Makes curl HTTP POST. Even if it is NULL.
     * If needed, CURLOPT_POSTFIELDSIZE must have been set prior to
     *  ...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_POSTFIELDSIZE_LARGE`

```

  case CURLOPT_POSTFIELDSIZE_LARGE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_POSTQUOTE`

```

  case CURLOPT_POSTQUOTE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_POSTREDIR`

```

  case CURLOPT_POSTREDIR:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PREQUOTE`

```
    break;
  case CURLOPT_PREQUOTE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PREREQDATA`

```
    break;
  case CURLOPT_PREREQDATA:
    data->set.prereq_userp = va_arg(param, void *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PREREQFUNCTION`

```
#endif
  case CURLOPT_PREREQFUNCTION:
    data->set.fprereq = va_arg(param, curl_prereq_callback);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PRE_PROXY`

```

  case CURLOPT_PRE_PROXY:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PRIVATE`

```

  case CURLOPT_PRIVATE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROGRESSDATA`

```

  case CURLOPT_PROGRESSDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROGRESSFUNCTION`

```
    break;
  case CURLOPT_PROGRESSFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROTOCOLS`

```

  case CURLOPT_PROTOCOLS:
    /* set the bitmask for the protocols that are allowed to be used for the
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROTOCOLS_STR`

```

  case CURLOPT_PROTOCOLS_STR: {
    argptr = va_arg(param, char *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSL_CIPHER_LIST:
    /* set a list of cipher we want to use in the SSL connection for proxy */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXYAUTH`

```

  case CURLOPT_PROXYAUTH:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXYHEADER`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXYHEADER:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXYPASSWORD`

```
    break;
  case CURLOPT_PROXYPASSWORD:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXYPORT`

```

  case CURLOPT_PROXYPORT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXYTYPE`

```

  case CURLOPT_PROXYTYPE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXYUSERNAME`

```
    break;
  case CURLOPT_PROXYUSERNAME:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXYUSERPWD`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXYUSERPWD: {
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_CAINFO`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_CAINFO:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_CAINFO_BLOB`

```
    break;
  case CURLOPT_PROXY_CAINFO_BLOB:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_CAPATH`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_CAPATH:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_CRLFILE`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_CRLFILE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_ISSUERCERT`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_ISSUERCERT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_ISSUERCERT_BLOB`

```
    break;
  case CURLOPT_PROXY_ISSUERCERT_BLOB:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_KEYPASSWD`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_KEYPASSWD:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_PINNEDPUBLICKEY`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_PINNEDPUBLICKEY:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SERVICE_NAME`

```
  case CURLOPT_SOCKS5_GSSAPI_SERVICE:
  case CURLOPT_PROXY_SERVICE_NAME:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSLCERT`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSLCERT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSLCERTTYPE`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSLCERTTYPE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSLCERT_BLOB`

```
    break;
  case CURLOPT_PROXY_SSLCERT_BLOB:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSLKEY`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSLKEY:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSLKEYTYPE`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSLKEYTYPE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSLKEY_BLOB`

```
    break;
  case CURLOPT_PROXY_SSLKEY_BLOB:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSLVERSION`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSLVERSION:
#endif
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSL_CIPHER_LIST`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSL_CIPHER_LIST:
    /* set a list of cipher we want to use in the SSL connection for proxy */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSL_OPTIONS`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSL_OPTIONS:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSL_VERIFYHOST`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSL_VERIFYHOST:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_SSL_VERIFYPEER`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSL_VERIFYPEER:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_TLS13_CIPHERS`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_TLS13_CIPHERS:
    if(Curl_ssl_supports(data, SSLSUPP_TLS13_CIPHERSUITES)) {
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_TLSAUTH_PASSWORD`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_TLSAUTH_PASSWORD:
    result = Curl_setstropt(&data->set.str[STRING_TLSAUTH_PASSWORD_PROXY],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_TLSAUTH_TYPE`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_TLSAUTH_TYPE:
    argptr = va_arg(param, char *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_TLSAUTH_USERNAME`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_TLSAUTH_USERNAME:
    result = Curl_setstropt(&data->set.str[STRING_TLSAUTH_USERNAME_PROXY],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PROXY_TRANSFER_MODE`

```

  case CURLOPT_PROXY_TRANSFER_MODE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_PUT`

```
  case CURLOPT_UPLOAD:
  case CURLOPT_PUT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_QUICK_EXIT`

```
#endif
  case CURLOPT_QUICK_EXIT:
    data->set.quick_exit = (0 != va_arg(param, long)) ? 1L:0L;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_QUOTE`

```
    break;
  case CURLOPT_QUOTE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RANDOM_FILE`

```
#endif
  case CURLOPT_RANDOM_FILE:
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RANGE`

```

  case CURLOPT_RANGE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_READDATA`

```
#endif
  case CURLOPT_READDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_READFUNCTION`

```
    break;
  case CURLOPT_READFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_REDIR_PROTOCOLS`

```

  case CURLOPT_REDIR_PROTOCOLS:
    /* set the bitmask for the protocols that libcurl is allowed to follow to,
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_REDIR_PROTOCOLS_STR`

```

  case CURLOPT_REDIR_PROTOCOLS_STR: {
    argptr = va_arg(param, char *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_REFERER`

```

  case CURLOPT_REFERER:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_REQUEST_TARGET`

```
    break;
  case CURLOPT_REQUEST_TARGET:
    result = Curl_setstropt(&data->set.str[STRING_TARGET],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RESOLVE`

```

  case CURLOPT_RESOLVE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RESOLVER_START_DATA`

```

  case CURLOPT_RESOLVER_START_DATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RESOLVER_START_FUNCTION`

```

  case CURLOPT_RESOLVER_START_FUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RESUME_FROM`

```
    break;
  case CURLOPT_RESUME_FROM:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RESUME_FROM_LARGE`

```
    break;
  case CURLOPT_RESUME_FROM_LARGE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RTSP_CLIENT_CSEQ`

```

  case CURLOPT_RTSP_CLIENT_CSEQ:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RTSP_REQUEST`

```
#ifndef CURL_DISABLE_RTSP
  case CURLOPT_RTSP_REQUEST:
  {
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RTSP_SERVER_CSEQ`

```

  case CURLOPT_RTSP_SERVER_CSEQ:
    /* Same as the above, but for server-initiated requests */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RTSP_SESSION_ID`

```

  case CURLOPT_RTSP_SESSION_ID:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RTSP_STREAM_URI`

```

  case CURLOPT_RTSP_STREAM_URI:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_RTSP_TRANSPORT`

```

  case CURLOPT_RTSP_TRANSPORT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SASL_AUTHZID`

```

  case CURLOPT_SASL_AUTHZID:
    /* Authorization identity (identity to act as) */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SASL_IR`

```

  case CURLOPT_SASL_IR:
    /* Enable/disable SASL initial response */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SEEKDATA`

```
    break;
  case CURLOPT_SEEKDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SEEKFUNCTION`

```
    break;
  case CURLOPT_SEEKFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SERVER_RESPONSE_TIMEOUT`

```
    break;
  case CURLOPT_SERVER_RESPONSE_TIMEOUT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SERVER_RESPONSE_TIMEOUT_MS`

```
    break;
  case CURLOPT_SERVER_RESPONSE_TIMEOUT_MS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SERVICE_NAME`

```
#endif
  case CURLOPT_SERVICE_NAME:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SHARE`

```

  case CURLOPT_SHARE:
  {
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SOCKOPTDATA`

```

  case CURLOPT_SOCKOPTDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SOCKOPTFUNCTION`

```

  case CURLOPT_SOCKOPTFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SOCKS5_AUTH`

```

  case CURLOPT_SOCKS5_AUTH:
    data->set.socks5auth = (unsigned char)va_arg(param, unsigned long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SOCKS5_GSSAPI_NEC`

```
#if defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)
  case CURLOPT_SOCKS5_GSSAPI_NEC:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SOCKS5_GSSAPI_SERVICE`

```
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_SOCKS5_GSSAPI_SERVICE:
  case CURLOPT_PROXY_SERVICE_NAME:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SOCKS_PROXY`

```
     *
     * If the proxy is set to "" (and CURLOPT_SOCKS_PROXY is set to "" or NULL)
     * we explicitly say that we do not want to use a proxy
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_AUTH_TYPES`

```
    /* we only include SSH options if explicitly built to support SSH */
  case CURLOPT_SSH_AUTH_TYPES:
    data->set.ssh_auth_types = (int)va_arg(par...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_COMPRESSION`

```

  case CURLOPT_SSH_COMPRESSION:
    data->set.ssh_compression = (0 != va_arg(param, long))?TRUE:FALSE;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_HOSTKEYDATA`

```

  case CURLOPT_SSH_HOSTKEYDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_HOSTKEYFUNCTION`

```

  case CURLOPT_SSH_HOSTKEYFUNCTION:
    /* the callback to check the hostkey without the knownhost file */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_HOST_PUBLIC_KEY_MD5`

```
    break;
  case CURLOPT_SSH_HOST_PUBLIC_KEY_MD5:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_HOST_PUBLIC_KEY_SHA256`

```
#ifdef USE_LIBSSH2
  case CURLOPT_SSH_HOST_PUBLIC_KEY_SHA256:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_KEYDATA`

```

  case CURLOPT_SSH_KEYDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_KEYFUNCTION`

```

  case CURLOPT_SSH_KEYFUNCTION:
    /* setting to NULL is fine since the ssh.c functions themselves will
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_KNOWNHOSTS`

```

  case CURLOPT_SSH_KNOWNHOSTS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_PRIVATE_KEYFILE`

```

  case CURLOPT_SSH_PRIVATE_KEYFILE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSH_PUBLIC_KEYFILE`

```

  case CURLOPT_SSH_PUBLIC_KEYFILE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSLCERT`

```
    break;
  case CURLOPT_SSLCERT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSLCERTTYPE`

```
#endif
  case CURLOPT_SSLCERTTYPE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSLCERT_BLOB`

```
    break;
  case CURLOPT_SSLCERT_BLOB:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSLENGINE`

```
#endif
  case CURLOPT_SSLENGINE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSLENGINE_DEFAULT`

```

  case CURLOPT_SSLENGINE_DEFAULT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSLKEY`

```
#endif
  case CURLOPT_SSLKEY:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSLKEYTYPE`

```
#endif
  case CURLOPT_SSLKEYTYPE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSLKEY_BLOB`

```
    break;
  case CURLOPT_SSLKEY_BLOB:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSLVERSION`

```

  case CURLOPT_SSLVERSION:
#ifndef CURL_DISABLE_PROXY
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_CIPHER_LIST`

```
    break;
  case CURLOPT_SSL_CIPHER_LIST:
    /* set a list of cipher we want to use in the SSL connection */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_CTX_DATA`

```
    break;
  case CURLOPT_SSL_CTX_DATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_CTX_FUNCTION`

```
#endif
  case CURLOPT_SSL_CTX_FUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_EC_CURVES`

```

  case CURLOPT_SSL_EC_CURVES:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_ENABLE_ALPN`

```
    break;
  case CURLOPT_SSL_ENABLE_ALPN:
    data->set.ssl_enable_alpn = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_ENABLE_NPN`

```
    break;
  case CURLOPT_SSL_ENABLE_NPN:
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_FALSESTART`

```
    break;
  case CURLOPT_SSL_FALSESTART:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_OPTIONS`

```

  case CURLOPT_SSL_OPTIONS:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_SESSIONID_CACHE`

```

  case CURLOPT_SSL_SESSIONID_CACHE:
    data->set.ssl.primary.cache_session = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_VERIFYHOST`

```
#endif
  case CURLOPT_SSL_VERIFYHOST:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_VERIFYPEER`

```
    break;
  case CURLOPT_SSL_VERIFYPEER:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SSL_VERIFYSTATUS`

```
#endif
  case CURLOPT_SSL_VERIFYSTATUS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_STDERR`

```
     * Set to a void * that should receive all error writes. This
     * defaults to CURLOPT_STDERR for normal operations.
     */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_STREAM_DEPENDS`

```
#endif
  case CURLOPT_STREAM_DEPENDS:
  case CURLOPT_STREAM_DEPENDS_E:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_STREAM_DEPENDS_E`

```
  case CURLOPT_STREAM_DEPENDS:
  case CURLOPT_STREAM_DEPENDS_E:
  {
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_STREAM_WEIGHT`

```
    break;
  case CURLOPT_STREAM_WEIGHT:
#if defined(USE_HTTP2) || defined(USE_HTTP3)
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_SUPPRESS_CONNECT_HEADERS`

```
    break;
  case CURLOPT_SUPPRESS_CONNECT_HEADERS:
    data->set.suppress_connect_headers = (0 != va_arg(param, long))?TRUE:FALSE;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TCP_FASTOPEN`

```
    break;
  case CURLOPT_TCP_FASTOPEN:
#if defined(CONNECT_DATA_IDEMPOTENT) || defined(MSG_FASTOPEN) || \
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TCP_KEEPALIVE`

```
#endif
  case CURLOPT_TCP_KEEPALIVE:
    data->set.tcp_keepalive = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TCP_KEEPCNT`

```
    break;
  case CURLOPT_TCP_KEEPCNT:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TCP_KEEPIDLE`

```
    break;
  case CURLOPT_TCP_KEEPIDLE:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TCP_KEEPINTVL`

```
    break;
  case CURLOPT_TCP_KEEPINTVL:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TCP_NODELAY`

```

  case CURLOPT_TCP_NODELAY:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TELNETOPTIONS`

```
#ifndef CURL_DISABLE_TELNET
  case CURLOPT_TELNETOPTIONS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TFTP_BLKSIZE`

```
    break;
  case CURLOPT_TFTP_BLKSIZE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TFTP_NO_OPTIONS`

```
#ifndef CURL_DISABLE_TFTP
  case CURLOPT_TFTP_NO_OPTIONS:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TIMECONDITION`

```
    break;
  case CURLOPT_TIMECONDITION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TIMEOUT`

```
    break;
  case CURLOPT_TIMEOUT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TIMEOUT_MS`

```

  case CURLOPT_TIMEOUT_MS:
    uarg = va_arg(param, unsigned long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TIMEVALUE`

```
    break;
  case CURLOPT_TIMEVALUE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TIMEVALUE_LARGE`

```

  case CURLOPT_TIMEVALUE_LARGE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TLS13_CIPHERS`

```
#endif
  case CURLOPT_TLS13_CIPHERS:
    if(Curl_ssl_supports(data, SSLSUPP_TLS13_CIPHERSUITES)) {
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TLSAUTH_PASSWORD`

```
#endif
  case CURLOPT_TLSAUTH_PASSWORD:
    result = Curl_setstropt(&data->set.str[STRING_TLSAUTH_PASSWORD],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TLSAUTH_TYPE`

```
#endif
  case CURLOPT_TLSAUTH_TYPE:
    argptr = va_arg(param, char *);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TLSAUTH_USERNAME`

```
#ifdef USE_TLS_SRP
  case CURLOPT_TLSAUTH_USERNAME:
    result = Curl_setstropt(&data->set.str[STRING_TLSAUTH_USERNAME],
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TRAILERDATA`

```
    break;
  case CURLOPT_TRAILERDATA:
#ifndef CURL_DISABLE_HTTP
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TRAILERFUNCTION`

```
    break;
  case CURLOPT_TRAILERFUNCTION:
#ifndef CURL_DISABLE_HTTP
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TRANSFERTEXT`

```
#endif
  case CURLOPT_TRANSFERTEXT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_TRANSFER_ENCODING`

```

  case CURLOPT_TRANSFER_ENCODING:
    data->set.http_transfer_encoding = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_UNIX_SOCKET_PATH`

```
#ifdef USE_UNIX_SOCKETS
  case CURLOPT_UNIX_SOCKET_PATH:
    data->set.abstract_unix_socket = FALSE;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_UNRESTRICTED_AUTH`

```

  case CURLOPT_UNRESTRICTED_AUTH:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_UPKEEP_INTERVAL_MS`

```
#endif
  case CURLOPT_UPKEEP_INTERVAL_MS:
    arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_UPLOAD`

```
    break;
  case CURLOPT_UPLOAD:
  case CURLOPT_PUT:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_UPLOAD_BUFFERSIZE`

```

  case CURLOPT_UPLOAD_BUFFERSIZE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_URL`

```
    break;
  case CURLOPT_URL:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_USERAGENT`

```

  case CURLOPT_USERAGENT:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_USERNAME`

```

  case CURLOPT_USERNAME:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_USERPWD`

```

  case CURLOPT_USERPWD:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_USE_SSL`

```
#ifdef USE_SSL
  case CURLOPT_USE_SSL:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_VERBOSE`

```
    break;
  case CURLOPT_VERBOSE:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_WILDCARDMATCH`

```
#ifndef CURL_DISABLE_FTP
  case CURLOPT_WILDCARDMATCH:
    data->set.wildcard_enabled = (0 != va_arg(param, long));
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_WRITEDATA`

```
    break;
  case CURLOPT_WRITEDATA:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_WRITEFUNCTION`

```
    break;
  case CURLOPT_WRITEFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_WS_OPTIONS`

```
#ifdef USE_WEBSOCKETS
  case CURLOPT_WS_OPTIONS: {
    bool raw;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_XFERINFOFUNCTION`

```

  case CURLOPT_XFERINFOFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLOPT_XOAUTH2_BEARER`

```

  case CURLOPT_XOAUTH2_BEARER:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLPROTO_ALL`

```
       external inputs and want to restrict what protocol(s) to deal
       with. Defaults to CURLPROTO_ALL. */
    data->set.allowed_protocols = (cur...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLPROXY_HTTP`

```
    arg = va_arg(param, long);
    if((arg < CURLPROXY_HTTP) || (arg > CURLPROXY_SOCKS5_HOSTNAME))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLPROXY_SOCKS5_HOSTNAME`

```
    arg = va_arg(param, long);
    if((arg < CURLPROXY_HTTP) || (arg > CURLPROXY_SOCKS5_HOSTNAME))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLSSLOPT_ALLOW_BEAST`

```
    data->set.ssl.primary.ssl_options = (unsigned char)(arg & 0xff);
    data->set.ssl.enable_beast = !!(arg & CURLSSLOPT_ALLOW_BEAST);
    data->set....
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLSSLOPT_AUTO_CLIENT_CERT`

```
    data->set.ssl.native_ca_store = !!(arg & CURLSSLOPT_NATIVE_CA);
    data->set.ssl.auto_client_cert = !!(arg & CURLSSLOPT_AUTO_CLIENT_CERT);
    /*...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLSSLOPT_NATIVE_CA`

```
    data->set.ssl.revoke_best_effort = !!(arg & CURLSSLOPT_REVOKE_BEST_EFFORT);
    data->set.ssl.native_ca_store = !!(arg & CURLSSLOPT_NATIVE_CA);
  ...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLSSLOPT_NO_PARTIALCHAIN`

```
    data->set.ssl.no_revoke = !!(arg & CURLSSLOPT_NO_REVOKE);
    data->set.ssl.no_partialchain = !!(arg & CURLSSLOPT_NO_PARTIALCHAIN);
    data->set....
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLSSLOPT_NO_REVOKE`

```
    data->set.ssl.enable_beast = !!(arg & CURLSSLOPT_ALLOW_BEAST);
    data->set.ssl.no_revoke = !!(arg & CURLSSLOPT_NO_REVOKE);
    data->set.ssl.no_...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLSSLOPT_REVOKE_BEST_EFFORT`

```
    data->set.ssl.no_partialchain = !!(arg & CURLSSLOPT_NO_PARTIALCHAIN);
    data->set.ssl.revoke_best_effort = !!(arg & CURLSSLOPT_REVOKE_BEST_EFFOR...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLU`

```
    break;
  case CURLOPT_CURLU:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLUSESSL_LAST`

```
    arg = va_arg(param, long);
    if((arg < CURLUSESSL_NONE) || (arg >= CURLUSESSL_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLUSESSL_NONE`

```
    arg = va_arg(param, long);
    if((arg < CURLUSESSL_NONE) || (arg >= CURLUSESSL_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLWS_RAW_MODE`

```
    arg = va_arg(param, long);
    raw = (arg & CURLWS_RAW_MODE);
    data->set.ws_raw_mode = raw;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_BLOB_COPY`

```
  /* free the previous storage at `blobp' and replace by a dynamic storage
     copy of blob. If CURL_BLOB_COPY is set, the data is copied. */

```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_ALTSVC`

```
#endif
#ifndef CURL_DISABLE_ALTSVC
  case CURLOPT_ALTSVC:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_AWS`

```

#if !defined(CURL_DISABLE_AWS)
  case CURLOPT_AWS_SIGV4:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_BINDLOCAL`

```
    break;
#ifndef CURL_DISABLE_BINDLOCAL
  case CURLOPT_LOCALPORT:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_COOKIES`

```

#if !defined(CURL_DISABLE_COOKIES)
  case CURLOPT_COOKIE:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_DOH`

```
    break;
#ifndef CURL_DISABLE_DOH
  case CURLOPT_DOH_SSL_VERIFYPEER:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_FORM_API`

```

#ifndef CURL_DISABLE_FORM_API
  case CURLOPT_HTTPPOST:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_FTP`

```

#ifndef CURL_DISABLE_FTP
  case CURLOPT_FTP_FILEMETHOD:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_HSTS`

```

#ifndef CURL_DISABLE_HSTS
      if(data->share->hsts == data->hsts)
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_HTTP`

```
    data->set.opt_no_body = (0 != va_arg(param, long));
#ifndef CURL_DISABLE_HTTP
    if(data->set.opt_no_body)
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_IMAP`

```
#if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_SMTP) ||       \
    !defined(CURL_DISABLE_IMAP)
# if !defined(CURL_DISABLE_HTTP) || !defined...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_MIME`

```
    !defined(CURL_DISABLE_IMAP)
# if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_MIME)
  case CURLOPT_HTTPHEADER:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_MQTT`

```
    /* MQTT "borrows" some of the HTTP options */
#if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_MQTT)
  case CURLOPT_COPYPOSTFIELDS:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_NETRC`

```
#endif
#ifndef CURL_DISABLE_NETRC
  case CURLOPT_NETRC:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_PROXY`

```
    break;
#ifndef CURL_DISABLE_PROXY
  case CURLOPT_PROXY_SSL_CIPHER_LIST:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_RTSP`

```
    break;
#ifndef CURL_DISABLE_RTSP
  case CURLOPT_RTSP_REQUEST:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_SHUFFLE_DNS`

```
    break;
#ifndef CURL_DISABLE_SHUFFLE_DNS
  case CURLOPT_DNS_SHUFFLE_ADDRESSES:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_SMTP`

```

#if !defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_SMTP) ||       \
    !defined(CURL_DISABLE_IMAP)
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_TELNET`

```
#endif
#ifndef CURL_DISABLE_TELNET
  case CURLOPT_TELNETOPTIONS:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_DISABLE_TFTP`

```
    break;
#ifndef CURL_DISABLE_TFTP
  case CURLOPT_TFTP_NO_OPTIONS:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_HTTP_VERSION_1_0`

```
      break;
    case CURL_HTTP_VERSION_1_0:
    case CURL_HTTP_VERSION_1_1:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_HTTP_VERSION_1_1`

```
    case CURL_HTTP_VERSION_1_0:
    case CURL_HTTP_VERSION_1_1:
      /* accepted */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_HTTP_VERSION_2TLS`

```
       * lower implementations that they should recognize independently? */
      arg = CURL_HTTP_VERSION_2TLS;
#endif
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_HTTP_VERSION_2_0`

```
#ifdef USE_HTTP2
    case CURL_HTTP_VERSION_2_0:
    case CURL_HTTP_VERSION_2TLS:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_HTTP_VERSION_2_PRIOR_KNOWLEDGE`

```
    case CURL_HTTP_VERSION_2TLS:
    case CURL_HTTP_VERSION_2_PRIOR_KNOWLEDGE:
      /* accepted */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_HTTP_VERSION_3`

```
#ifdef USE_HTTP3
    case CURL_HTTP_VERSION_3:
    case CURL_HTTP_VERSION_3ONLY:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_HTTP_VERSION_3ONLY`

```
    case CURL_HTTP_VERSION_3:
    case CURL_HTTP_VERSION_3ONLY:
      /* accepted */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_HTTP_VERSION_NONE`

```
    switch(arg) {
    case CURL_HTTP_VERSION_NONE:
#ifdef USE_HTTP2
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_IPRESOLVE_V6`

```
    arg = va_arg(param, long);
    if((arg < CURL_IPRESOLVE_WHATEVER) || (arg > CURL_IPRESOLVE_V6))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_IPRESOLVE_WHATEVER`

```
    arg = va_arg(param, long);
    if((arg < CURL_IPRESOLVE_WHATEVER) || (arg > CURL_IPRESOLVE_V6))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_LIST_ONLY_PROTOCOL`

```

#ifdef CURL_LIST_ONLY_PROTOCOL
  case CURLOPT_DIRLISTONLY:
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_LOCK_ACCESS_SINGLE`

```
      /* clear all cookies */
      Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
      Curl_cookie_clearall(data->cookies);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_LOCK_DATA_COOKIE`

```
      /* clear all cookies */
      Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
      Curl_cookie_clearall(data->cookies);
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_LOCK_DATA_DNS`

```

      if(data->share->specifier & (1<< CURL_LOCK_DATA_DNS)) {
        /* use shared host cache */
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_LOCK_DATA_PSL`

```
#ifdef USE_LIBPSL
      if(data->share->specifier & (1 << CURL_LOCK_DATA_PSL))
        data->psl = &data->share->psl;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_LOCK_DATA_SHARE`

```
    if(data->share) {
      Curl_share_lock(data, CURL_LOCK_DATA_SHARE, CURL_LOCK_ACCESS_SINGLE);

```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_MAX_INPUT_LENGTH`

```
  if(s) {
    if(strlen(s) > CURL_MAX_INPUT_LENGTH)
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_NETRC_IGNORED`

```
    arg = va_arg(param, long);
    if((arg < CURL_NETRC_IGNORED) || (arg >= CURL_NETRC_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_NETRC_LAST`

```
    arg = va_arg(param, long);
    if((arg < CURL_NETRC_IGNORED) || (arg >= CURL_NETRC_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_REDIR_GET_ALL`

```
     * Set the behavior of POST when redirecting
     * CURL_REDIR_GET_ALL - POST is changed to GET after 301 and 302
     * CURL_REDIR_POST_301 - POS...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_REDIR_POST_301`

```
     * CURL_REDIR_GET_ALL - POST is changed to GET after 301 and 302
     * CURL_REDIR_POST_301 - POST is kept as POST after 301
     * CURL_REDIR_POS...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_REDIR_POST_302`

```
     * CURL_REDIR_POST_301 - POST is kept as POST after 301
     * CURL_REDIR_POST_302 - POST is kept as POST after 302
     * CURL_REDIR_POST_303 - P...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_REDIR_POST_303`

```
     * CURL_REDIR_POST_302 - POST is kept as POST after 302
     * CURL_REDIR_POST_303 - POST is kept as POST after 303
     * CURL_REDIR_POST_ALL - P...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_REDIR_POST_ALL`

```
     * CURL_REDIR_POST_303 - POST is kept as POST after 303
     * CURL_REDIR_POST_ALL - POST is kept as POST after 301, 302 and 303
     * other - PO...
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_ANNOUNCE`

```

    case CURL_RTSPREQ_ANNOUNCE:
      rtspreq = RTSPREQ_ANNOUNCE;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_DESCRIBE`

```

    case CURL_RTSPREQ_DESCRIBE:
      rtspreq = RTSPREQ_DESCRIBE;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_GET_PARAMETER`

```

    case CURL_RTSPREQ_GET_PARAMETER:
      rtspreq = RTSPREQ_GET_PARAMETER;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_OPTIONS`

```
    switch(in_rtspreq) {
    case CURL_RTSPREQ_OPTIONS:
      rtspreq = RTSPREQ_OPTIONS;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_PAUSE`

```

    case CURL_RTSPREQ_PAUSE:
      rtspreq = RTSPREQ_PAUSE;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_PLAY`

```

    case CURL_RTSPREQ_PLAY:
      rtspreq = RTSPREQ_PLAY;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_RECEIVE`

```

    case CURL_RTSPREQ_RECEIVE:
      rtspreq = RTSPREQ_RECEIVE;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_RECORD`

```

    case CURL_RTSPREQ_RECORD:
      rtspreq = RTSPREQ_RECORD;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_SETUP`

```

    case CURL_RTSPREQ_SETUP:
      rtspreq = RTSPREQ_SETUP;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_SET_PARAMETER`

```

    case CURL_RTSPREQ_SET_PARAMETER:
      rtspreq = RTSPREQ_SET_PARAMETER;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_RTSPREQ_TEARDOWN`

```

    case CURL_RTSPREQ_TEARDOWN:
      rtspreq = RTSPREQ_TEARDOWN;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_SSLVERSION_DEFAULT`

```

      if(version < CURL_SSLVERSION_DEFAULT ||
         version == CURL_SSLVERSION_SSLv2 ||
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_SSLVERSION_LAST`

```
         version == CURL_SSLVERSION_SSLv3 ||
         version >= CURL_SSLVERSION_LAST ||
         version_max < CURL_SSLVERSION_MAX_NONE ||
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_SSLVERSION_MAX_LAST`

```
         version_max < CURL_SSLVERSION_MAX_NONE ||
         version_max >= CURL_SSLVERSION_MAX_LAST)
        return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_SSLVERSION_MAX_NONE`

```
         version >= CURL_SSLVERSION_LAST ||
         version_max < CURL_SSLVERSION_MAX_NONE ||
         version_max >= CURL_SSLVERSION_MAX_LAST)
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_SSLVERSION_SSLv2`

```
      if(version < CURL_SSLVERSION_DEFAULT ||
         version == CURL_SSLVERSION_SSLv2 ||
         version == CURL_SSLVERSION_SSLv3 ||
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_SSLVERSION_SSLv3`

```
         version == CURL_SSLVERSION_SSLv2 ||
         version == CURL_SSLVERSION_SSLv3 ||
         version >= CURL_SSLVERSION_LAST ||
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_TIMECOND_LAST`

```
    arg = va_arg(param, long);
    if((arg < CURL_TIMECOND_NONE) || (arg >= CURL_TIMECOND_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURL_TIMECOND_NONE`

```
    arg = va_arg(param, long);
    if((arg < CURL_TIMECOND_NONE) || (arg >= CURL_TIMECOND_LAST))
      return CURLE_BAD_FUNCTION_ARGUMENT;
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLcode`

```

CURLcode Curl_setstropt(char **charp, const char *s)
{
```

[↑ Back to docs](setopt_c_docs.md)

### `CURLoption`

```
 */
CURLcode Curl_vsetopt(struct Curl_easy *data, CURLoption option, va_list param)
{
```

[↑ Back to docs](setopt_c_docs.md)

### `C_SSLVERSION_MAX_VALUE`

```
#define C_SSLVERSION_VALUE(x) (x & 0xffff)
#define C_SSLVERSION_MAX_VALUE(x) ((unsigned long)x & 0xffff0000)

```

[↑ Back to docs](setopt_c_docs.md)

### `C_SSLVERSION_VALUE`

```

#define C_SSLVERSION_VALUE(x) (x & 0xffff)
#define C_SSLVERSION_MAX_VALUE(x) ((unsigned long)x & 0xffff0000)
```

[↑ Back to docs](setopt_c_docs.md)

### `Can`

```
    /*
     * Set cookie file to read and parse. Can be used multiple times.
     */
```

[↑ Back to docs](setopt_c_docs.md)

### `Cap`

```
     * The application kindly asks for a differently sized upload buffer.
     * Cap it to sensible.
     */
```

[↑ Back to docs](setopt_c_docs.md)

### `Check`

```
      /*
       *  Check that requested length does not overflow the size_t type.
       */
```

[↑ Back to docs](setopt_c_docs.md)

### `Content`

```
     * If the encoding is set to NULL we do not send an Accept-Encoding header
     * and ignore an received Content-Encoding header.
     *
```

[↑ Back to docs](setopt_c_docs.md)

### `Cookie`

```
    /*
     * Cookie string to send to the remote server in the request.
     */
```

[↑ Back to docs](setopt_c_docs.md)

### `CookieInfo`

```
       */
      struct CookieInfo *newcookies =
        Curl_cookie_init(data, NULL, data->cookies, data->set.cookiesession);
```

[↑ Back to docs](setopt_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_RtspReq`

```
    long in_rtspreq = va_arg(param, long);
    Curl_RtspReq rtspreq = RTSPREQ_NONE;
    switch(in_rtspreq) {
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_all_content_encodings`

```
      char all[256];
      Curl_all_content_encodings(all, sizeof(all));
      result = Curl_setstropt(&data->set.str[STRING_ENCODING], all);
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_altsvc_ctrl`

```
    }
    result = Curl_altsvc_ctrl(data->asi, arg);
    if(result)
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_altsvc_init`

```
    if(!data->asi) {
      data->asi = Curl_altsvc_init();
      if(!data->asi)
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_altsvc_load`

```
    if(argptr)
      (void)Curl_altsvc_load(data->asi, argptr);
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_cookie_add`

```
          /* HTTP Header format line */
          Curl_cookie_add(data, data->cookies, TRUE, FALSE, argptr + 11, NULL,
                          NULL,...
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_cookie_cleanup`

```
        Curl_cookie_clearall(data->cookies);
        Curl_cookie_cleanup(data->cookies);
      }
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_cookie_clearall`

```
           container */
        Curl_cookie_clearall(data->cookies);
        Curl_cookie_cleanup(data->cookies);
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_cookie_clearsess`

```
      Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
      Curl_cookie_clearsess(data->cookies);
      Curl_share_unlock(data,...
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_cookie_init`

```
      struct CookieInfo *newcookies =
        Curl_cookie_init(data, NULL, data->cookies, data->set.cookiesession);
      if(!newcookies)
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_cookie_loadfiles`

```
      /* reload cookies from file */
      Curl_cookie_loadfiles(data);
      break;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_data_priority_add_child`

```
    if(!dep || GOOD_EASY_HANDLE(dep)) {
      return Curl_data_priority_add_child(dep, data,
                                          option == CURLO...
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_vsetopt(struct Curl_easy *data, CURLoption option, va_list param)
{
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_flush_cookies`

```
      /* flush cookies to file, takes care of the locking */
      Curl_flush_cookies(data, FALSE);
    }
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_getn_scheme_handler`

```
    if(tlen) {
      const struct Curl_handler *h = Curl_getn_scheme_handler(token, tlen);

```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_handler`

```
    if(tlen) {
      const struct Curl_handler *h = Curl_getn_scheme_handler(token, tlen);

```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_hsts_cleanup`

```
        /* first free the private one if any */
        Curl_hsts_cleanup(&data->hsts);
        data->hsts = data->share->hsts;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_hsts_init`

```
    if(!data->hsts) {
      data->hsts = Curl_hsts_init();
      if(!data->hsts)
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_memdup0`

```
        */
        char *p = Curl_memdup0(argptr, (size_t)data->set.postfieldsize);
        if(!p)
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_mime_cleanpart`

```
    data->set.opt_no_body = FALSE; /* this is implied */
    Curl_mime_cleanpart(data->state.formp);
    Curl_safefree(data->state.formp);
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_mime_set_subparts`

```
     */
    result = Curl_mime_set_subparts(&data->set.mimepost,
                                    va_arg(param, curl_mime *), FALSE);
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_parse_interface`

```

  result = Curl_parse_interface(option, len, &dev, &iface, &host);
  if(result)
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_parse_login_details`

```

    result = Curl_parse_login_details(option, len, &user, &passwd, NULL);
    if(result)
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_safefree`

```

  Curl_safefree(*charp);

```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_set_dns_interface`

```
      return result;
    result = Curl_set_dns_interface(data, data->set.str[STRING_DNS_INTERFACE]);
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_set_dns_local_ip4`

```
      return result;
    result = Curl_set_dns_local_ip4(data, data->set.str[STRING_DNS_LOCAL_IP4]);
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_set_dns_local_ip6`

```
      return result;
    result = Curl_set_dns_local_ip6(data, data->set.str[STRING_DNS_LOCAL_IP6]);
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_set_dns_servers`

```
      return result;
    result = Curl_set_dns_servers(data, data->set.str[STRING_DNS_SERVERS]);
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_setblobopt`

```

CURLcode Curl_setblobopt(struct curl_blob **blobp,
                         const struct curl_blob *blob)
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_setstropt`

```

CURLcode Curl_setstropt(char **charp, const char *s)
{
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_share`

```
      /* clear all cookies */
      Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
      Curl_cookie_clearall(data->cookies);
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_share_lock`

```
      /* clear all cookies */
      Curl_share_lock(data, CURL_LOCK_DATA_COOKIE, CURL_LOCK_ACCESS_SINGLE);
      Curl_cookie_clearall(data->cookies);
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_share_unlock`

```
      Curl_cookie_clearall(data->cookies);
      Curl_share_unlock(data, CURL_LOCK_DATA_COOKIE);
    }
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_ssl_cert_status_request`

```
     */
    if(!Curl_ssl_cert_status_request()) {
      result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_ssl_conn_config_update`

```
    /* Update the current connection ssl_config. */
    Curl_ssl_conn_config_update(data, FALSE);
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_ssl_false_start`

```
     */
    if(!Curl_ssl_false_start(data)) {
      result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_ssl_set_engine`

```
      if(!result) {
        result = Curl_ssl_set_engine(data, argptr);
      }
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_ssl_set_engine_default`

```
    Curl_safefree(data->set.str[STRING_SSL_ENGINE]);
    result = Curl_ssl_set_engine_default(data);
    break;
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_ssl_supports`

```
  case CURLOPT_CA_CACHE_TIMEOUT:
    if(Curl_ssl_supports(data, SSLSUPP_CA_CACHE)) {
      arg = va_arg(param, long);
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_urldecode`

```
    if(!result && u)
      result = Curl_urldecode(u, 0, &data->set.str[STRING_PROXYUSERNAME], NULL,
                              REJECT_ZERO);
```

[↑ Back to docs](setopt_c_docs.md)

### `Curl_vsetopt`

```
/*
 * Do not make Curl_vsetopt() static: it is called from
 * packages/OS400/ccsidcurl.c.
```

[↑ Back to docs](setopt_c_docs.md)

### `Custom`

```
    /*
     * Custom pointer to pass the header write callback function
     */
```

[↑ Back to docs](setopt_c_docs.md)


## D

### `DEBUGASSERT`

```

  DEBUGASSERT(userp);
  DEBUGASSERT(passwdp);
```

[↑ Back to docs](setopt_c_docs.md)

### `DEBUGBUILD`

```
  va_end(arg);
#ifdef DEBUGBUILD
  if(result == CURLE_BAD_FUNCTION_ARGUMENT)
```

[↑ Back to docs](setopt_c_docs.md)

### `DEBUGF`

```
    break;
  case CURLOPT_DEBUGFUNCTION:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `DER`

```
    break;
  case CURLOPT_HEADER:
    /*
```

[↑ Back to docs](setopt_c_docs.md)

### `DIGEST`

```

    /* the DIGEST_IE bit is only used to set a special marker, for all the
       rest we need to handle it as normal DIGEST */
```

[↑ Back to docs](setopt_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
