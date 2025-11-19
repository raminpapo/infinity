# Keywords Index: socks_sspi.c

**Source:** `third_party/curl/lib/socks_sspi.c`
**Total Keywords:** 344

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `API`

```
  int result;
  /* Needs GSS-API authentication */
  SECURITY_STATUS status;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `AcquireCredentialsHandle`

```

  status = s_pSecFn->AcquireCredentialsHandle(NULL,
                                              (TCHAR *) TEXT("Kerberos"),
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `access`

```

  infof(data, "SOCKS5 access with%s protection granted.",
        (socksreq[0] == 0)?"out GSS-API data":
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `acquire`

```
  if(check_sspi_err(data, status, "AcquireCredentialsHandle")) {
    failf(data, "Failed to acquire credentials.");
    free(service_name);
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `actualread`

```
  CURLcode code;
  ssize_t actualread;
  ssize_t written;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `analyse`

```

    /* analyse response */

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `attributes`

```
      s_pSecFn->DeleteSecurityContext(&sspi_context);
      failf(data, "Failed to query security context attributes.");
      return CURLE_COULDNT_CO...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `authenticated`

```

  /* Everything is good so far, user was authenticated! */
  status = s_pSecFn->QueryCredentialsAttributes(&cred_handle,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `authentication`

```
  int result;
  /* Needs GSS-API authentication */
  SECURITY_STATUS status;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `avoid`

```
        (gss_enc == 0)?"no":((gss_enc == 1)?"integrity":"confidentiality") );
  /* force to no data protection, avoid encryption/decryption for now */...
```

[↑ Back to docs](socks_sspi_c_docs.md)


## B

### `BufferType`

```

  sspi_recv_token.BufferType = SECBUFFER_TOKEN;
  sspi_recv_token.cbBuffer = 0;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `based`

```
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC reference implementations on which this is based is
   * therefore a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `below`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `break`

```
    if(status != SEC_I_CONTINUE_NEEDED)
      break;

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `buffer`

```
     status != SEC_I_CONTINUE_NEEDED) {
    char buffer[STRERROR_LEN];
    failf(data, "SSPI error: %s failed: %s", function,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `byte`

```
#include "curl_sspi.h"
#include "curl_multibyte.h"
#include "warnless.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `CURLE_COULDNT_CONNECT`

```
    s_pSecFn->FreeCredentialsHandle(&cred_handle);
    return CURLE_COULDNT_CONNECT;
  }
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `CURLE_OK`

```
  */
  return CURLE_OK;
}
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!service_name)
      return CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `CURL_DISABLE_PROXY`

```

#if defined(USE_WINDOWS_SSPI) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  else {
#ifndef CURL_DISABLE_VERBOSE_STRINGS
    char *user_utf8 = curlx_convert_tchar_to_UTF8(names.sUserName);
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `CURLcode`

```
/* This is the SSPI-using version of this function */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                 ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `CredHandle`

```
  SecPkgContext_Sizes sspi_sizes;
  CredHandle cred_handle;
  CtxtHandle sspi_context;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `CtxtHandle`

```
  CredHandle cred_handle;
  CtxtHandle sspi_context;
  PCtxtHandle context_handle = NULL;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Curl_SOCKS5_gssapi_negotiate`

```
/* This is the SSPI-using version of this function */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                 ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Curl_blockread_all`

```

    result = Curl_blockread_all(cf, data, (char *)socksreq, 4, &actualread);
    if(result || (actualread != 4)) {
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Curl_cfilter`

```
/* This is the SSPI-using version of this function */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                 ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Curl_conn_cf_send`

```

      written = Curl_conn_cf_send(cf->next, data, (char *)socksreq, 4, &code);
      if(code || (4 != written)) {
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Curl_easy`

```
 */
static int check_sspi_err(struct Curl_easy *data,
                          SECURITY_STATUS status,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Curl_sspi_strerror`

```
    failf(data, "SSPI error: %s failed: %s", function,
          Curl_sspi_strerror(status, buffer, sizeof(buffer)));
    return 1;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `cfilters`

```
#include "sendf.h"
#include "cfilters.h"
#include "connect.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `char`

```
                          SECURITY_STATUS status,
                          const char *function)
{
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `check_sspi_err`

```
 */
static int check_sspi_err(struct Curl_easy *data,
                          SECURITY_STATUS status,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `clear`

```
  /*
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `code`

```
/* This is the SSPI-using version of this function */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                 ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `com`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `compuserve`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `conf_req`

```
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
   * set ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `confidentiality`

```
  gss_enc = 0; /* no data protection */
  /* do confidentiality protection if supported */
  if(sspi_ret_flags & ISC_REQ_CONFIDENTIALITY)
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `conn`

```
#include "cfilters.h"
#include "connect.h"
#include "strerror.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `connect`

```
#include "cfilters.h"
#include "connect.h"
#include "strerror.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `connectdata`

```
{
  struct connectdata *conn = cf->conn;
  curl_socket_t sock = conn->sock[cf->sockindex];
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `const`

```
                          SECURITY_STATUS status,
                          const char *function)
{
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `containing`

```
   *
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `context`

```
  CredHandle cred_handle;
  CtxtHandle sspi_context;
  PCtxtHandle context_handle = NULL;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `context_handle`

```
  CtxtHandle sspi_context;
  PCtxtHandle context_handle = NULL;
  SecPkgCredentials_Names names;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `cred_handle`

```
  SecPkgContext_Sizes sspi_sizes;
  CredHandle cred_handle;
  CtxtHandle sspi_context;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `credentials`

```
  if(check_sspi_err(data, status, "AcquireCredentialsHandle")) {
    failf(data, "Failed to acquire credentials.");
    free(service_name);
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `curl_multibyte`

```
#include "curl_sspi.h"
#include "curl_multibyte.h"
#include "warnless.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `curl_socket_t`

```
  struct connectdata *conn = cf->conn;
  curl_socket_t sock = conn->sock[cf->sockindex];
  CURLcode code;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `curl_sspi`

```
#include "socks.h"
#include "curl_sspi.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `curlx_nonblock`

```

  (void)curlx_nonblock(sock, FALSE);

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `curlx_unicodefree`

```

    curlx_unicodefree(sname);

```

[↑ Back to docs](socks_sspi_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `DecryptMessage`

```

    status = s_pSecFn->DecryptMessage(&sspi_context,
                                      &wrap_desc,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `DeleteSecurityContext`

```
      s_pSecFn->FreeCredentialsHandle(&cred_handle);
      s_pSecFn->DeleteSecurityContext(&sspi_context);
      if(sspi_recv_token.pvBuffer)
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `data`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `decryption`

```
        (gss_enc == 0)?"no":((gss_enc == 1)?"integrity":"confidentiality") );
  /* force to no data protection, avoid encryption/decryption for now */...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `defined`

```

#if defined(USE_WINDOWS_SSPI) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `determine`

```
    s_pSecFn->FreeContextBuffer(names.sUserName);
    failf(data, "Failed to determine username.");
    return CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)


## E

### `EncryptMessage`

```
    }
    status = s_pSecFn->EncryptMessage(&sspi_context,
                                      KERB_WRAP_NO_ENCRYPT,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Everything`

```

  /* Everything is good so far, user was authenticated! */
  status = s_pSecFn->QueryCredentialsAttributes(&cred_handle,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `else`

```
  }
  else {
    service_name = malloc(service_length +
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `encapsulated`

```
   *
   *  - "token" is the GSS-API encapsulated protection level
   *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `encapsulating`

```
   *
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `encryption`

```

  /* Do encryption */
  socksreq[0] = 1;    /* GSS-API subnegotiation version */
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `endif`

```
    curlx_unicodefree(user_utf8);
#endif
    s_pSecFn->FreeContextBuffer(names.sUserName);
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `error`

```
#include "connect.h"
#include "strerror.h"
#include "timeval.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `errors`

```
  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                        ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `exchange`

```
  unsigned long qop;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *service = data->set.str[STRING_PROXY_SERVI...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `expiry`

```
  SecPkgCredentials_Names names;
  TimeStamp expiry;
  char *service_name = NULL;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `extract`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_sspi_c_docs.md)


## F

### `FALSE`

```

  (void)curlx_nonblock(sock, FALSE);

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Failed`

```
  if(check_sspi_err(data, status, "AcquireCredentialsHandle")) {
    failf(data, "Failed to acquire credentials.");
    free(service_name);
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `For`

```

  /* For later use if encryption is required
     conn->socks5_gssapi_enctype = socksreq[0];
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `FreeContextBuffer`

```
    if(sspi_recv_token.pvBuffer) {
      s_pSecFn->FreeContextBuffer(sspi_recv_token.pvBuffer);
      sspi_recv_token.pvBuffer = NULL;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `FreeCredentialsHandle`

```
    free(service_name);
    s_pSecFn->FreeCredentialsHandle(&cred_handle);
    return CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `failed`

```
    char buffer[STRERROR_LEN];
    failf(data, "SSPI error: %s failed: %s", function,
          Curl_sspi_strerror(status, buffer, sizeof(buffer)));
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `failf`

```
    char buffer[STRERROR_LEN];
    failf(data, "SSPI error: %s failed: %s", function,
          Curl_sspi_strerror(status, buffer, sizeof(buffer)));
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `far`

```

  /* Everything is good so far, user was authenticated! */
  status = s_pSecFn->QueryCredentialsAttributes(&cred_handle,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `fault`

```
   * The NEC reference implementations on which this is based is
   * therefore at fault
   *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `field`

```
   *
   *  - "len" is the length of the "token" field in octets
   *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `files`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `first`

```

    /* ignore the first (VER) byte */
    if(socksreq[1] == 255) { /* status / message type */
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `for`

```
  unsigned long qop;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *service = data->set.str[STRING_PROXY_SERVI...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `force`

```
        (gss_enc == 0)?"no":((gss_enc == 1)?"integrity":"confidentiality") );
  /* force to no data protection, avoid encryption/decryption for now */...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `free`

```
    failf(data, "Failed to acquire credentials.");
    free(service_name);
    s_pSecFn->FreeCredentialsHandle(&cred_handle);
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `function`

```
/*
 * Helper sspi error functions.
 */
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `functions`

```
/*
 * Helper sspi error functions.
 */
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)


## G

### `GSS`

```
  int result;
  /* Needs GSS-API authentication */
  SECURITY_STATUS status;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `good`

```

  /* Everything is good so far, user was authenticated! */
  status = s_pSecFn->QueryCredentialsAttributes(&cred_handle,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `granted`

```

  infof(data, "SOCKS5 access with%s protection granted.",
        (socksreq[0] == 0)?"out GSS-API data":
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `gss_enc`

```
  unsigned long sspi_ret_flags = 0;
  unsigned char gss_enc;
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `gss_seal`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `gss_unseal`

```
   * required protection level using gss_seal()/gss_wrap() with conf_req
   * set to FALSE. The token is verified using gss_unseal()/
   * gss_unwrap(...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `gss_unwrap`

```
   * set to FALSE. The token is verified using gss_unseal()/
   * gss_unwrap().
   *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `gss_wrap`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_sspi_c_docs.md)


## H

### `Helper`

```
/*
 * Helper sspi error functions.
 */
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `header`

```
  unsigned long qop;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *service = data->set.str[STRING_PROXY_SERVI...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `here`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `host`

```
    service_name = malloc(service_length +
                          strlen(conn->socks_proxy.host.name) + 2);
    if(!service_name)
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `htons`

```
      socksreq[1] = 1;    /* authentication message type */
      us_length = htons((unsigned short)sspi_send_token.cbBuffer);
      memcpy(socksreq +...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)


## I

### `ISC_REQ_ALLOCATE_MEMORY`

```
                                                 ISC_REQ_MUTUAL_AUTH |
                                                 ISC_REQ_ALLOCATE_MEMORY |
    ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `ISC_REQ_CONFIDENTIALITY`

```
                                                 ISC_REQ_ALLOCATE_MEMORY |
                                                 ISC_REQ_CONFIDENTIALITY |
...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `ISC_REQ_INTEGRITY`

```
  /* else do integrity protection */
  else if(sspi_ret_flags & ISC_REQ_INTEGRITY)
    gss_enc = 1;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `ISC_REQ_MUTUAL_AUTH`

```
                                                 sname,
                                                 ISC_REQ_MUTUAL_AUTH |
                       ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `ISC_REQ_REPLAY_DETECT`

```
                                                 ISC_REQ_CONFIDENTIALITY |
                                                 ISC_REQ_REPLAY_DETECT,
   ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `InitializeSecurityContext`

```

    status = s_pSecFn->InitializeSecurityContext(&cred_handle,
                                                 context_handle,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Invalid`

```
    if(socksreq[1] != 1) { /* status / message type */
      failf(data, "Invalid SSPI authentication response type (%u %u).",
            (unsigned i...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `ifndef`

```
  else {
#ifndef CURL_DISABLE_VERBOSE_STRINGS
    char *user_utf8 = curlx_convert_tchar_to_UTF8(names.sUserName);
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `ignore`

```

    /* ignore the first (VER) byte */
    if(socksreq[1] == 255) { /* status / message type */
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `implementations`

```
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC reference implementations on which this is based is
   * therefore a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `info`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `infof`

```
    char *user_utf8 = curlx_convert_tchar_to_UTF8(names.sUserName);
    infof(data, "SOCKS5 server authenticated user %s with GSS-API.",
          (us...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `initialise`

```
        s_pSecFn->FreeContextBuffer(sspi_recv_token.pvBuffer);
      failf(data, "Failed to initialise security context.");
      return CURLE_COULDNT...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `input_desc`

```
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
  SecBufferDesc input_desc, output_desc, wrap_desc;
  SecPkgContext_Sizes sspi_sizes;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `integrity`

```
    gss_enc = 2;
  /* else do integrity protection */
  else if(sspi_ret_flags & ISC_REQ_INTEGRITY)
```

[↑ Back to docs](socks_sspi_c_docs.md)


## K

### `KERB_WRAP_NO_ENCRYPT`

```
    status = s_pSecFn->EncryptMessage(&sspi_context,
                                      KERB_WRAP_NO_ENCRYPT,
                                     ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Kerberos`

```
  status = s_pSecFn->AcquireCredentialsHandle(NULL,
                                              (TCHAR *) TEXT("Kerberos"),
                        ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `keep`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_sspi_c_docs.md)


## L

### `LEN`

```
     status != SEC_I_CONTINUE_NEEDED) {
    char buffer[STRERROR_LEN];
    failf(data, "SSPI error: %s failed: %s", function,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `last`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `later`

```

  /* For later use if encryption is required
     conn->socks5_gssapi_enctype = socksreq[0];
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `len`

```
  char *service_name = NULL;
  unsigned short us_length;
  unsigned long qop;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `length`

```
  char *service_name = NULL;
  unsigned short us_length;
  unsigned long qop;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `level`

```
   *  - "mtyp" is the message type, here 2 to represent a protection
   *    -level negotiation message
   *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `like`

```

  /*   GSS-API request looks like
   * +----+------+-----+----------------+
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `long`

```
  SECURITY_STATUS status;
  unsigned long sspi_ret_flags = 0;
  unsigned char gss_enc;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `looks`

```

  /*   GSS-API request looks like
   * +----+------+-----+----------------+
```

[↑ Back to docs](socks_sspi_c_docs.md)


## M

### `MTYP`

```
   * +----+------+-----+----------------+
   * |VER | MTYP | LEN |     TOKEN      |
   * +----+------+----------------------+
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Markus`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Moeller`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `malloc`

```
  else {
    service_name = malloc(service_length +
                          strlen(conn->socks_proxy.host.name) + 2);
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `markus_moeller`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `memcpy`

```
      us_length = htons((unsigned short)sspi_send_token.cbBuffer);
      memcpy(socksreq + 2, &us_length, sizeof(short));

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `message`

```
      socksreq[0] = 1;    /* GSS-API subnegotiation version */
      socksreq[1] = 1;    /* authentication message type */
      us_length = htons((un...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `msnprintf`

```
      return CURLE_OUT_OF_MEMORY;
    msnprintf(service_name, service_length +
              strlen(conn->socks_proxy.host.name) + 2, "%s/%s",
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `mtyp`

```
   *  +------+------+------+.......................+
   *  + ver  | mtyp | len  |   token               |
   *  +------+------+------+...................
```

[↑ Back to docs](socks_sspi_c_docs.md)


## N

### `NEC`

```
    s_pSecFn->FreeCredentialsHandle(&cred_handle);
    return CURLE_COULDNT_CONNECT;
  }
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `NULL`

```
  CtxtHandle sspi_context;
  PCtxtHandle context_handle = NULL;
  SecPkgCredentials_Names names;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Needs`

```
  int result;
  /* Needs GSS-API authentication */
  SECURITY_STATUS status;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `name`

```
  PCtxtHandle context_handle = NULL;
  SecPkgCredentials_Names names;
  TimeStamp expiry;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `names`

```
  PCtxtHandle context_handle = NULL;
  SecPkgCredentials_Names names;
  TimeStamp expiry;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `need`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `negotiation`

```
    if(sspi_send_token.cbBuffer) {
      socksreq[0] = 1;    /* GSS-API subnegotiation version */
      socksreq[1] = 1;    /* authentication message ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `next`

```

      written = Curl_conn_cf_send(cf->next, data, (char *)socksreq, 4, &code);
      if(code || (4 != written)) {
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `now`

```
    infof(data, "SOCKS5 server authenticated user %s with GSS-API.",
          (user_utf8 ? user_utf8 : "(unknown)"));
    curlx_unicodefree(user_utf8...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `ntohs`

```
    memcpy(&us_length, socksreq + 2, sizeof(short));
    us_length = ntohs(us_length);

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `number`

```
   *
   *  - "ver" is the protocol version number, here 1 to represent the
   *    first version of the SOCKS/GSS-API protocol
```

[↑ Back to docs](socks_sspi_c_docs.md)


## O

### `octet`

```
   *  +------+------+------+.......................+
   *  + 0x01 | 0x02 | 0x02 | up to 2^16 - 1 octets |
   *  +------+------+------+...................
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `octets`

```
   *  +------+------+------+.......................+
   *  + 0x01 | 0x02 | 0x02 | up to 2^16 - 1 octets |
   *  +------+------+------+...................
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `only`

```
  unsigned long qop;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *service = data->set.str[STRING_PROXY_SERVI...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `order`

```
#include "strdup.h"
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `out`

```
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
  SecBufferDesc input_desc, output_desc, wrap_desc;
  SecPkgContext_Sizes sspi_sizes;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `output_desc`

```
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
  SecBufferDesc input_desc, output_desc, wrap_desc;
  SecPkgContext_Sizes sspi_sizes;
```

[↑ Back to docs](socks_sspi_c_docs.md)


## P

### `PCtxtHandle`

```
  CtxtHandle sspi_context;
  PCtxtHandle context_handle = NULL;
  SecPkgCredentials_Names names;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `PUCHAR`

```
           sspi_w_token[0].cbBuffer);
    memcpy((PUCHAR) sspi_send_token.pvBuffer +(int)sspi_w_token[0].cbBuffer,
           sspi_w_token[1].pvBuffer...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `prepare`

```

  /* prepare service name */
  if(strchr(service, '/')) {
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `produced`

```
   *
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `protected`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `protection`

```

  gss_enc = 0; /* no data protection */
  /* do confidentiality protection if supported */
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `protocol`

```
   *
   *  - "ver" is the protocol version number, here 1 to represent the
   *    first version of the SOCKS/GSS-API protocol
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_sspi_c_docs.md)


## Q

### `QueryContextAttributes`

```
  else {
    status = s_pSecFn->QueryContextAttributes(&sspi_context,
                                              SECPKG_ATTR_SIZES,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `QueryCredentialAttributes`

```
  s_pSecFn->FreeCredentialsHandle(&cred_handle);
  if(check_sspi_err(data, status, "QueryCredentialAttributes")) {
    s_pSecFn->DeleteSecurityContext...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `QueryCredentialsAttributes`

```
  /* Everything is good so far, user was authenticated! */
  status = s_pSecFn->QueryCredentialsAttributes(&cred_handle,
                             ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `qop`

```
  unsigned short us_length;
  unsigned long qop;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `query`

```
      s_pSecFn->DeleteSecurityContext(&sspi_context);
      failf(data, "Failed to query security context attributes.");
      return CURLE_COULDNT_CO...
```

[↑ Back to docs](socks_sspi_c_docs.md)


## R

### `RFC1961`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `rcmd`

```
  const char *service = data->set.str[STRING_PROXY_SERVICE_NAME] ?
    data->set.str[STRING_PROXY_SERVICE_NAME]  : "rcmd";
  const size_t service_leng...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `reference`

```
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC reference implementations on which this is based is
   * therefore a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `rejected`

```
    if(socksreq[1] == 255) { /* status / message type */
      failf(data, "User was rejected by the SOCKS5 server (%u %u).",
            (unsigned in...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `represent`

```
   *
   *  - "ver" is the protocol version number, here 1 to represent the
   *    first version of the SOCKS/GSS-API protocol
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `request`

```

  /*   GSS-API request looks like
   * +----+------+-----+----------------+
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `required`

```
   * The token is produced by encapsulating an octet containing the
   * required protection level using gss_seal()/gss_wrap() with conf_req
   * set ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `response`

```

    /* analyse response */

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `result`

```
  ssize_t written;
  int result;
  /* Needs GSS-API authentication */
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `return`

```
          Curl_sspi_strerror(status, buffer, sizeof(buffer)));
    return 1;
  }
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `room`

```
  unsigned long qop;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *service = data->set.str[STRING_PROXY_SERVI...
```

[↑ Back to docs](socks_sspi_c_docs.md)


## S

### `SECBUFFER_DATA`

```
    sspi_w_token[0].BufferType = SECBUFFER_STREAM;
    sspi_w_token[1].BufferType = SECBUFFER_DATA;
    sspi_w_token[1].cbBuffer = 0;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SECBUFFER_PADDING`

```
    memcpy(sspi_w_token[1].pvBuffer, &gss_enc, 1);
    sspi_w_token[2].BufferType = SECBUFFER_PADDING;
    sspi_w_token[2].cbBuffer = sspi_sizes.cbBlo...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SECBUFFER_STREAM`

```
    wrap_desc.cBuffers = 2;
    sspi_w_token[0].BufferType = SECBUFFER_STREAM;
    sspi_w_token[1].BufferType = SECBUFFER_DATA;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SECBUFFER_TOKEN`

```

  sspi_recv_token.BufferType = SECBUFFER_TOKEN;
  sspi_recv_token.cbBuffer = 0;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SECBUFFER_VERSION`

```
  input_desc.pBuffers = &sspi_recv_token;
  input_desc.ulVersion = SECBUFFER_VERSION;

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SECPKG_ATTR_SIZES`

```
    status = s_pSecFn->QueryContextAttributes(&sspi_context,
                                              SECPKG_ATTR_SIZES,
                        ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SECPKG_CRED_ATTR_NAMES`

```
  status = s_pSecFn->QueryCredentialsAttributes(&cred_handle,
                                                SECPKG_CRED_ATTR_NAMES,
                ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SECPKG_CRED_OUTBOUND`

```
                                              (TCHAR *) TEXT("Kerberos"),
                                              SECPKG_CRED_OUTBOUND,
        ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SECURITY_NATIVE_DREP`

```
                                                 0,
                                                 SECURITY_NATIVE_DREP,
                           ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SECURITY_STATUS`

```
static int check_sspi_err(struct Curl_easy *data,
                          SECURITY_STATUS status,
                          const char *function)
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SEC_E_OK`

```
{
  if(status != SEC_E_OK &&
     status != SEC_I_COMPLETE_AND_CONTINUE &&
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SEC_I_COMPLETE_AND_CONTINUE`

```
  if(status != SEC_E_OK &&
     status != SEC_I_COMPLETE_AND_CONTINUE &&
     status != SEC_I_COMPLETE_NEEDED &&
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SEC_I_COMPLETE_NEEDED`

```
     status != SEC_I_COMPLETE_AND_CONTINUE &&
     status != SEC_I_COMPLETE_NEEDED &&
     status != SEC_I_CONTINUE_NEEDED) {
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SEC_I_CONTINUE_NEEDED`

```
     status != SEC_I_COMPLETE_NEEDED &&
     status != SEC_I_CONTINUE_NEEDED) {
    char buffer[STRERROR_LEN];
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SOCKS`

```
/* This is the SSPI-using version of this function */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                 ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SOCKS5`

```
/* This is the SSPI-using version of this function */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
                                 ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SSPI`

```

#if defined(USE_WINDOWS_SSPI) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `STRERROR_LEN`

```
     status != SEC_I_CONTINUE_NEEDED) {
    char buffer[STRERROR_LEN];
    failf(data, "SSPI error: %s failed: %s", function,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `STRING_PROXY_SERVICE_NAME`

```
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *service = data->set.str[STRING_PROXY_SERVICE_NAME] ?
    data->...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SecBuffer`

```
  unsigned char gss_enc;
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
  SecBufferDesc input_desc, output_desc, wrap_desc;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SecBufferDesc`

```
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
  SecBufferDesc input_desc, output_desc, wrap_desc;
  SecPkgContext_Sizes sspi_sizes;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SecPkgContext_Sizes`

```
  SecBufferDesc input_desc, output_desc, wrap_desc;
  SecPkgContext_Sizes sspi_sizes;
  CredHandle cred_handle;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `SecPkgCredentials_Names`

```
  PCtxtHandle context_handle = NULL;
  SecPkgCredentials_Names names;
  TimeStamp expiry;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `See`

```
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
   * The NEC ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Sending`

```
  /*
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `security`

```
        s_pSecFn->FreeContextBuffer(sspi_recv_token.pvBuffer);
      failf(data, "Failed to initialise security context.");
      return CURLE_COULDNT...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `seems`

```
  /*
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `send`

```
#include "urldata.h"
#include "sendf.h"
#include "cfilters.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sendf`

```
#include "urldata.h"
#include "sendf.h"
#include "cfilters.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sending`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `server`

```
    if(socksreq[1] == 255) { /* status / message type */
      failf(data, "User was rejected by the SOCKS5 server (%u %u).",
            (unsigned in...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `service`

```
  TimeStamp expiry;
  char *service_name = NULL;
  unsigned short us_length;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `service_length`

```
    data->set.str[STRING_PROXY_SERVICE_NAME]  : "rcmd";
  const size_t service_length = strlen(service);

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `service_name`

```
  TimeStamp expiry;
  char *service_name = NULL;
  unsigned short us_length;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `short`

```
  char *service_name = NULL;
  unsigned short us_length;
  unsigned long qop;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `size_t`

```
  CURLcode code;
  ssize_t actualread;
  ssize_t written;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sizeof`

```
    failf(data, "SSPI error: %s failed: %s", function,
          Curl_sspi_strerror(status, buffer, sizeof(buffer)));
    return 1;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sname`

```
  for(;;) {
    TCHAR *sname;

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sock`

```
#include "timeval.h"
#include "socks.h"
#include "curl_sspi.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sockindex`

```
  struct connectdata *conn = cf->conn;
  curl_socket_t sock = conn->sock[cf->sockindex];
  CURLcode code;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `socks`

```
#include "timeval.h"
#include "socks.h"
#include "curl_sspi.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `socks5_gssapi_enctype`

```
  /* For later use if encryption is required
     conn->socks5_gssapi_enctype = socksreq[0];
     if(socksreq[0] != 0)
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `socks5_gssapi_nec`

```

  if(data->set.socks5_gssapi_nec) {
    us_length = htons((unsigned short)1);
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `socks5_sspi_context`

```
     if(socksreq[0] != 0)
       conn->socks5_sspi_context = sspi_context;
     else {
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `socks_proxy`

```
    service_name = malloc(service_length +
                          strlen(conn->socks_proxy.host.name) + 2);
    if(!service_name)
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `socksreq`

```
  unsigned long qop;
  unsigned char socksreq[4]; /* room for GSS-API exchange header only */
  const char *service = data->set.str[STRING_PROXY_SERVI...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `some`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `ssize_t`

```
  CURLcode code;
  ssize_t actualread;
  ssize_t written;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sspi`

```
#include "socks.h"
#include "curl_sspi.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sspi_context`

```
  CredHandle cred_handle;
  CtxtHandle sspi_context;
  PCtxtHandle context_handle = NULL;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sspi_recv_token`

```
  unsigned char gss_enc;
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
  SecBufferDesc input_desc, output_desc, wrap_desc;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sspi_ret_flags`

```
  SECURITY_STATUS status;
  unsigned long sspi_ret_flags = 0;
  unsigned char gss_enc;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sspi_send_token`

```
  unsigned char gss_enc;
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
  SecBufferDesc input_desc, output_desc, wrap_desc;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sspi_sizes`

```
  SecBufferDesc input_desc, output_desc, wrap_desc;
  SecPkgContext_Sizes sspi_sizes;
  CredHandle cred_handle;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `sspi_w_token`

```
  unsigned char gss_enc;
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
  SecBufferDesc input_desc, output_desc, wrap_desc;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `static`

```
 */
static int check_sspi_err(struct Curl_easy *data,
                          SECURITY_STATUS status,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `status`

```
static int check_sspi_err(struct Curl_easy *data,
                          SECURITY_STATUS status,
                          const char *function)
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `strchr`

```
  /* prepare service name */
  if(strchr(service, '/')) {
    service_name = strdup(service);
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `strdup`

```
#include "warnless.h"
#include "strdup.h"
/* The last 3 #include files should be in this order */
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `strerror`

```
#include "connect.h"
#include "strerror.h"
#include "timeval.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `strlen`

```
    data->set.str[STRING_PROXY_SERVICE_NAME]  : "rcmd";
  const size_t service_length = strlen(service);

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `struct`

```
 */
static int check_sspi_err(struct Curl_easy *data,
                          SECURITY_STATUS status,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `subnegotiation`

```
    if(sspi_send_token.cbBuffer) {
      socksreq[0] = 1;    /* GSS-API subnegotiation version */
      socksreq[1] = 1;    /* authentication message ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `supported`

```
  gss_enc = 0; /* no data protection */
  /* do confidentiality protection if supported */
  if(sspi_ret_flags & ISC_REQ_CONFIDENTIALITY)
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `supports`

```

  infof(data, "SOCKS5 server supports GSS-API %s data protection.",
        (gss_enc == 0)?"no":((gss_enc == 1)?"integrity":"confidentiality") );
```

[↑ Back to docs](socks_sspi_c_docs.md)


## T

### `TCHAR`

```
  status = s_pSecFn->AcquireCredentialsHandle(NULL,
                                              (TCHAR *) TEXT("Kerberos"),
                        ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `TEXT`

```
  status = s_pSecFn->AcquireCredentialsHandle(NULL,
                                              (TCHAR *) TEXT("Kerberos"),
                        ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `TOKEN`

```
   * +----+------+-----+----------------+
   * |VER | MTYP | LEN |     TOKEN      |
   * +----+------+----------------------+
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `TRUE`

```
  }
  (void)curlx_nonblock(sock, TRUE);

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `TimeStamp`

```
  SecPkgCredentials_Names names;
  TimeStamp expiry;
  char *service_name = NULL;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `there`

```

  /* As long as we need to keep sending some context info, and there is no  */
  /* errors, keep sending it...                                       ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `therefore`

```
   * The NEC reference implementations on which this is based is
   * therefore at fault
   *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `timeval`

```
#include "strerror.h"
#include "timeval.h"
#include "socks.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `token`

```
  unsigned char gss_enc;
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
  SecBufferDesc input_desc, output_desc, wrap_desc;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `type`

```
      socksreq[0] = 1;    /* GSS-API subnegotiation version */
      socksreq[1] = 1;    /* authentication message type */
      us_length = htons((un...
```

[↑ Back to docs](socks_sspi_c_docs.md)


## U

### `USE_WINDOWS_SSPI`

```

#if defined(USE_WINDOWS_SSPI) && !defined(CURL_DISABLE_PROXY)

```

[↑ Back to docs](socks_sspi_c_docs.md)

### `User`

```
    if(socksreq[1] == 255) { /* status / message type */
      failf(data, "User was rejected by the SOCKS5 server (%u %u).",
            (unsigned in...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `unknown`

```
    infof(data, "SOCKS5 server authenticated user %s with GSS-API.",
          (user_utf8 ? user_utf8 : "(unknown)"));
    curlx_unicodefree(user_utf8...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `unsigned`

```
  SECURITY_STATUS status;
  unsigned long sspi_ret_flags = 0;
  unsigned char gss_enc;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "sendf.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `us_length`

```
  char *service_name = NULL;
  unsigned short us_length;
  unsigned long qop;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `use`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `user`

```
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 * Copyright (C) Markus Moeller, <markus_moeller@compuserve.com>
 *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `user_utf8`

```
#ifndef CURL_DISABLE_VERBOSE_STRINGS
    char *user_utf8 = curlx_convert_tchar_to_UTF8(names.sUserName);
    infof(data, "SOCKS5 server authenticated ...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `username`

```
    s_pSecFn->FreeContextBuffer(names.sUserName);
    failf(data, "Failed to determine username.");
    return CURLE_COULDNT_CONNECT;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `using`

```

/* This is the SSPI-using version of this function */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
```

[↑ Back to docs](socks_sspi_c_docs.md)


## V

### `VER`

```
   * +----+------+-----+----------------+
   * |VER | MTYP | LEN |     TOKEN      |
   * +----+------+----------------------+
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `ver`

```

/* This is the SSPI-using version of this function */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `verified`

```
   * required protection level using gss_seal()/gss_wrap() with conf_req
   * set to FALSE. The token is verified using gss_unseal()/
   * gss_unwrap(...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `version`

```

/* This is the SSPI-using version of this function */
CURLcode Curl_SOCKS5_gssapi_negotiate(struct Curl_cfilter *cf,
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `void`

```

  (void)curlx_nonblock(sock, FALSE);

```

[↑ Back to docs](socks_sspi_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `Where`

```
   *
   *   Where:
   *
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `warnless`

```
#include "curl_multibyte.h"
#include "warnless.h"
#include "strdup.h"
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `was`

```
    if(socksreq[1] == 255) { /* status / message type */
      failf(data, "User was rejected by the SOCKS5 server (%u %u).",
            (unsigned in...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `with`

```
    char *user_utf8 = curlx_convert_tchar_to_UTF8(names.sUserName);
    infof(data, "SOCKS5 server authenticated user %s with GSS-API.",
          (us...
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `wrap_desc`

```
  SecBuffer sspi_send_token, sspi_recv_token, sspi_w_token[3];
  SecBufferDesc input_desc, output_desc, wrap_desc;
  SecPkgContext_Sizes sspi_sizes;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `written`

```
  ssize_t actualread;
  ssize_t written;
  int result;
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `wrong`

```
  /*
   * Sending the encryption type in clear seems wrong. It should be
   * protected with gss_seal()/gss_wrap(). See RFC1961 extract below
```

[↑ Back to docs](socks_sspi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](socks_sspi_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](socks_sspi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
