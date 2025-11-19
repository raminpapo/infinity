# Keywords Index: spnego_sspi.c

**Source:** `third_party/curl/lib/vauth/spnego_sspi.c`
**Total Keywords:** 336

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `API`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Acquire`

```

    /* Acquire our credentials handle */
    nego->status = (DWORD)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `AcquireCredentialsHandle`

```
    nego->status = (DWORD)
      s_pSecFn->AcquireCredentialsHandle(NULL,
                                         (TCHAR *)TEXT(SP_NAME_NEGOTIATE),
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Allocate`

```

    /* Allocate our output buffer */
    nego->output_token = malloc(nego->token_max);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Allow`

```

      /* Allow proper cleanup of the identity structure */
      nego->p_identity = &nego->identity;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `address`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `again`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `allocated`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `already`

```
 *
 * This is used to decode an already encoded SPNEGO (Negotiate) challenge
 * message.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `any`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `anymore`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `anything`

```
     * rejected it (since we are again here). Exit with an error since we
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `attrs`

```
  SecBufferDesc resp_desc;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `auth`

```

#include "vauth/vauth.h"
#include "urldata.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `authentication`

```
  if(nego->context && nego->status == SEC_E_OK) {
    /* We finished successfully our part of authentication, but server
     * rejected it (since we ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## B

### `Base64`

```
{
  /* Base64 encode the already generated response */
  CURLcode result = Curl_base64_encode((const char *) nego->output_token,
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Bindings`

```
    if(nego->sslContext) {
      SEC_CHANNEL_BINDINGS channelBindings;
      SecPkgContext_Bindings pkgBindings;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `BindingsLength`

```
        chlg_buf[1].BufferType = SECBUFFER_CHANNEL_BINDINGS;
        chlg_buf[1].cbBuffer   = pkgBindings.BindingsLength;
        chlg_buf[1].pvBuffer...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `BufferType`

```
    chlg_desc.pBuffers     = &chlg_buf[0];
    chlg_buf[0].BufferType = SECBUFFER_TOKEN;
    chlg_buf[0].pvBuffer   = chlg;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `base`

```
#include "urldata.h"
#include "curl_base64.h"
#include "warnless.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `base64`

```
#include "urldata.h"
#include "curl_base64.h"
#include "warnless.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `being`

```
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotiate data struct being used and modified.
...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `better`

```
     * rejected it (since we are again here). Exit with an error since we
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `bool`

```
 */
bool Curl_auth_is_spnego_supported(void)
{
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `buffer`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CURLE_AUTH_ERROR`

```
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
    }
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
      infof(data, "SPNEGO handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
    }
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
    Curl_auth_cleanup_spnego(nego);
    return CURLE_LOGIN_DENIED;
  }
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!nego->spn)
      return CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```
    free(*outptr);
    result = CURLE_REMOTE_ACCESS_DENIED;
  }
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#if defined(CURL_DISABLE_VERBOSE_STRINGS)
  (void) data;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_auth_decode_spnego_message(struct Curl_easy *data,
                                         const char *user,
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CompleteAuthToken`

```
     nego->status == SEC_I_COMPLETE_AND_CONTINUE) {
    nego->status = (DWORD)s_pSecFn->CompleteAuthToken(nego->context,
                             ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CredHandle`

```
    /* Allocate our credentials handle */
    nego->credentials = calloc(1, sizeof(CredHandle));
    if(!nego->credentials)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `CtxtHandle`

```
    /* Allocate our new context handle */
    nego->context = calloc(1, sizeof(CtxtHandle));
    if(!nego->context)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_auth_build_spn`

```
    /* Generate our SPN */
    nego->spn = Curl_auth_build_spn(service, host, NULL);
    if(!nego->spn)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_auth_cleanup_spnego`

```
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
    return CURLE_LOGIN_DENIED;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_auth_create_spnego_message`

```
/*
 * Curl_auth_create_spnego_message()
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_auth_decode_spnego_message`

```
/*
 * Curl_auth_decode_spnego_message()
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_auth_is_spnego_supported`

```
/*
 * Curl_auth_is_spnego_supported()
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_base64_decode`

```
    if(*chlg64 != '=') {
      result = Curl_base64_decode(chlg64, &chlg, &chlglen);
      if(result)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_base64_encode`

```
  /* Base64 encode the already generated response */
  CURLcode result = Curl_base64_encode((const char *) nego->output_token,
                       ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_create_sspi_identity`

```
      /* Populate our identity structure */
      result = Curl_create_sspi_identity(user, password, &nego->identity);
      if(result)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_auth_decode_spnego_message(struct Curl_easy *data,
                                         const char *user,
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_safefree`

```
  /* Free the SPN and output token */
  Curl_safefree(nego->spn);
  Curl_safefree(nego->output_token);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_sspi_free_identity`

```
  /* Free our identity */
  Curl_sspi_free_identity(nego->p_identity);
  nego->p_identity = NULL;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Curl_sspi_strerror`

```
    failf(data, "InitializeSecurityContext failed: %s",
          Curl_sspi_strerror((int)nego->status, buffer, sizeof(buffer)));

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `calloc`

```
    /* Allocate our credentials handle */
    nego->credentials = calloc(1, sizeof(CredHandle));
    if(!nego->credentials)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `calls`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `cannot`

```
     * rejected it (since we are again here). Exit with an error since we
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `challenge`

```
 *
 * This is used to decode an already encoded SPNEGO (Negotiate) challenge
 * message.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `char`

```
CURLcode Curl_auth_decode_spnego_message(struct Curl_easy *data,
                                         const char *user,
                          ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `chlg`

```
 * host        [in]     - The hostname.
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotia...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `chlg64`

```
 * host        [in]     - The hostname.
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotia...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `chlg_buf`

```
  PSecPkgInfo SecurityPackage;
  SecBuffer chlg_buf[2];
  SecBuffer resp_buf;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `chlg_desc`

```
  SecBuffer resp_buf;
  SecBufferDesc chlg_desc;
  SecBufferDesc resp_desc;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `chlglen`

```
  CURLcode result = CURLE_OK;
  size_t chlglen = 0;
  unsigned char *chlg = NULL;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `clean`

```
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
    return CURLE_LOGIN_DENIED;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `cleaned`

```
 *
 * nego     [in/out] - The Negotiate data struct being cleaned up.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `cleanup`

```
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
    return CURLE_LOGIN_DENIED;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `com`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `comes`

```
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
    /* ssl context comes from Schannel.
    * When extended protection is used in IIS server,
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `compatibility`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `completion`

```
 * outptr      [in/out] - The address where a pointer to newly allocated memory
 *                        holding the result will be stored upon compl...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `const`

```
CURLcode Curl_auth_decode_spnego_message(struct Curl_easy *data,
                                         const char *user,
                          ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `context`

```

  if(nego->context && nego->status == SEC_E_OK) {
    /* We finished successfully our part of authentication, but server
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `could`

```
    if(nego->status != SEC_E_OK) {
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `credentials`

```

  if(!nego->credentials) {
    /* Do we have credentials to use or are we using single sign-on? */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `curl_base64`

```
#include "urldata.h"
#include "curl_base64.h"
#include "warnless.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `curl_multibyte`

```
#include "warnless.h"
#include "curl_multibyte.h"
#include "sendf.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `curlx_uztoul`

```
    chlg_buf[0].pvBuffer   = chlg;
    chlg_buf[0].cbBuffer   = curlx_uztoul(chlglen);

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `current`

```
    else
      /* Use the current Windows user */
      nego->p_identity = NULL;
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## D

### `DWORD`

```
    /* Query the security package for Negotiate */
    nego->status = (DWORD)s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
                            ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Decode`

```
  if(chlg64 && *chlg64) {
    /* Decode the base-64 encoded challenge message */
    if(*chlg64 != '=') {
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `DeleteSecurityContext`

```
  if(nego->context) {
    s_pSecFn->DeleteSecurityContext(nego->context);
    free(nego->context);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Domain`

```
 * data        [in]     - The session handle.
 * user        [in]     - The username in the format User or Domain\User.
 * password    [in]     - The ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `data`

```
#include "vauth/vauth.h"
#include "urldata.h"
#include "curl_base64.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `decode`

```
/*
 * Curl_auth_decode_spnego_message()
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `decoded`

```

  /* Free the decoded challenge as it is not required anymore */
  free(chlg);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `defined`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## E

### `Ensure`

```

    /* Ensure we have a valid challenge message */
    if(!chlg) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Exit`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `else`

```
    }
    else
      /* Use the current Windows user */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `empty`

```
    if(!chlg) {
      infof(data, "SPNEGO handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `encode`

```
 *
 * This is used to decode an already encoded SPNEGO (Negotiate) challenge
 * message.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `encoded`

```
 *
 * This is used to decode an already encoded SPNEGO (Negotiate) challenge
 * message.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `endif`

```
  (void) data;
#endif

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `error`

```
#include "sendf.h"
#include "strerror.h"

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `evaluate`

```
 *
 * This is used to evaluate if SPNEGO (Negotiate) is supported.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `expiry`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `extended`

```
    /* ssl context comes from Schannel.
    * When extended protection is used in IIS server,
    * we have to pass a second SecBuffer to the SecBuffe...
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## F

### `FALSE`

```

  return (status == SEC_E_OK ? TRUE : FALSE);
}
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `For`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Free`

```
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
  }
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `FreeContextBuffer`

```
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
  }
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `FreeCredentialsHandle`

```
  if(nego->credentials) {
    s_pSecFn->FreeCredentialsHandle(nego->credentials);
    free(nego->credentials);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `failed`

```
    char buffer[STRERROR_LEN];
    failf(data, "InitializeSecurityContext failed: %s",
          Curl_sspi_strerror((int)nego->status, buffer, sizeof(...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `failf`

```
    if(nego->status != SEC_E_OK) {
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `failure`

```
    if(!chlg) {
      infof(data, "SPNEGO handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `finished`

```
  if(nego->context && nego->status == SEC_E_OK) {
    /* We finished successfully our part of authentication, but server
     * rejected it (since we ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `for`

```

  /* Query the security package for Negotiate */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `format`

```
 * data        [in]     - The session handle.
 * user        [in]     - The username in the format User or Domain\User.
 * password    [in]     - The ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `free`

```
  /* Free the decoded challenge as it is not required anymore */
  free(chlg);

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `from`

```
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
    /* ssl context comes from Schannel.
    * When extended protection is used in IIS server,
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## G

### `GSS`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `GSS_ERROR`

```

  if(GSS_ERROR(nego->status)) {
    char buffer[STRERROR_LEN];
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Generate`

```
  if(!nego->spn) {
    /* Generate our SPN */
    nego->spn = Curl_auth_build_spn(service, host, NULL);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `generate`

```
 *
 * This is used to generate an already encoded SPNEGO (Negotiate) response
 * message ready for sending to the recipient.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `generated`

```
{
  /* Base64 encode the already generated response */
  CURLcode result = Curl_base64_encode((const char *) nego->output_token,
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `get`

```
    if(nego->status != SEC_E_OK) {
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## H

### `handle`

```
 *
 * data        [in]     - The session handle.
 * user        [in]     - The username in the format User or Domain\User.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `handshake`

```
    if(!chlg) {
      infof(data, "SPNEGO handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `havemultiplerequests`

```
  nego->havenegdata = FALSE;
  nego->havemultiplerequests = FALSE;
}
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `havenegdata`

```
  nego->havenoauthpersist = FALSE;
  nego->havenegdata = FALSE;
  nego->havemultiplerequests = FALSE;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `havenoauthpersist`

```
  nego->noauthpersist = FALSE;
  nego->havenoauthpersist = FALSE;
  nego->havenegdata = FALSE;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `here`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `holding`

```
 * outptr      [in/out] - The address where a pointer to newly allocated memory
 *                        holding the result will be stored upon compl...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `host`

```
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - The hostname.
 * chlg64      [in]     - The opti...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `hostname`

```
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - The hostname.
 * chlg64      [in]     - The opti...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## I

### `IIS`

```
    /* ssl context comes from Schannel.
    * When extended protection is used in IIS server,
    * we have to pass a second SecBuffer to the SecBuffe...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `ISC_REQ_CONFIDENTIALITY`

```
                                                     nego->spn,
                                                     ISC_REQ_CONFIDENTIALITY,
        ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `InitializeSecurityContext`

```
  /* Generate our challenge-response message */
  nego->status = (DWORD)s_pSecFn->InitializeSecurityContext(nego->credentials,
                       ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `identity`

```
    if(user && *user) {
      /* Populate our identity structure */
      result = Curl_create_sspi_identity(user, password, &nego->identity);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `ifdef`

```

#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
    /* ssl context comes from Schannel.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `imap`

```
 * password    [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `info`

```
    if(nego->status != SEC_E_OK) {
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `infof`

```
    if(!chlg) {
      infof(data, "SPNEGO handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `input`

```

    /* Setup the challenge "input" security buffer */
    chlg_desc.ulVersion    = SECBUFFER_VERSION;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `int`

```
    failf(data, "InitializeSecurityContext failed: %s",
          Curl_sspi_strerror((int)nego->status, buffer, sizeof(buffer)));

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `invent`

```
     * rejected it (since we are again here). Exit with an error since we
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `length`

```

  nego->output_token_length = resp_buf.cbBuffer;

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `long`

```
  SecBufferDesc resp_desc;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## M

### `Mechanism`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Minimum`

```
    * otherwise IIS will not pass the authentication (401 response).
    * Minimum supported version is Windows 7.
    * https://docs.microsoft.com/en...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `malloc`

```
    /* Allocate our output buffer */
    nego->output_token = malloc(nego->token_max);
    if(!nego->output_token)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `message`

```
/*
 * Curl_auth_decode_spnego_message()
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `microsoft`

```
    * Minimum supported version is Windows 7.
    * https://docs.microsoft.com/en-us/security-updates
    * /SecurityAdvisories/2009/973811
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `modified`

```
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotiate data struct being used and modified.
...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## N

### `NULL`

```
  size_t chlglen = 0;
  unsigned char *chlg = NULL;
  PSecPkgInfo SecurityPackage;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Negotiate`

```
 *
 * This is used to evaluate if SPNEGO (Negotiate) is supported.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Negotiation`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `None`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `nego`

```
/*
 * Curl_auth_is_spnego_supported()
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `negotiatedata`

```
                                         const char *chlg64,
                                         struct negotiatedata *nego)
{
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `new`

```

    /* Allocate our new context handle */
    nego->context = calloc(1, sizeof(CtxtHandle));
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `newly`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `noauthpersist`

```
  nego->token_max = 0;
  nego->noauthpersist = FALSE;
  nego->havenoauthpersist = FALSE;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `not`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `optional`

```
 * host        [in]     - The hostname.
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotia...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `otherwise`

```
    * we have to pass a second SecBuffer to the SecBufferDesc
    * otherwise IIS will not pass the authentication (401 response).
    * Minimum suppo...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `our`

```
  if(nego->context && nego->status == SEC_E_OK) {
    /* We finished successfully our part of authentication, but server
     * rejected it (since we ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `out`

```
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotiate data struct being used and modified.
...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `outlen`

```
 *                        holding the result will be stored upon completion.
 * outlen      [out]    - The length of the output message.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `outptr`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `output`

```

  if(!nego->output_token) {
    /* Query the security package for Negotiate */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `output_token`

```

  if(!nego->output_token) {
    /* Query the security package for Negotiate */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `output_token_length`

```

  nego->output_token_length = resp_buf.cbBuffer;

```

[↑ Back to docs](spnego_sspi_c_docs.md)


## P

### `PSecPkgInfo`

```
{
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Parameters`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Populate`

```
    if(user && *user) {
      /* Populate our identity structure */
      result = Curl_create_sspi_identity(user, password, &nego->identity);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Protected`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `p_identity`

```
      /* Allow proper cleanup of the identity structure */
      nego->p_identity = &nego->identity;
    }
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `package`

```

  /* Query the security package for Negotiate */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `pass`

```
 * user        [in]     - The username in the format User or Domain\User.
 * password    [in]     - The user's password.
 * service     [in]     - The...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `password`

```
 * user        [in]     - The username in the format User or Domain\User.
 * password    [in]     - The user's password.
 * service     [in]     - The...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `pointer`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `pop`

```
 * password    [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `proper`

```

      /* Allow proper cleanup of the identity structure */
      nego->p_identity = &nego->identity;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `protection`

```
    /* ssl context comes from Schannel.
    * When extended protection is used in IIS server,
    * we have to pass a second SecBuffer to the SecBuffe...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## Q

### `Query`

```

  /* Query the security package for Negotiate */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `QueryContextAttributes`

```
      pkgBindings.Bindings = &channelBindings;
      nego->status = (DWORD)s_pSecFn->QueryContextAttributes(
          nego->sslContext,
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `QuerySecurityPackageInfo`

```
  /* Query the security package for Negotiate */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
                                             ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## R

### `RFC4178`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Release`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Reset`

```

  /* Reset any variables */
  nego->status = 0;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Returns`

```
 *
 * Returns TRUE if Negotiate is supported by Windows SSPI.
 */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `ready`

```
 *
 * This is used to decode an already encoded SPNEGO (Negotiate) challenge
 * message.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `recipient`

```
 * This is used to generate an already encoded SPNEGO (Negotiate) response
 * message ready for sending to the recipient.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `rejected`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `required`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `resp_buf`

```
  SecBuffer chlg_buf[2];
  SecBuffer resp_buf;
  SecBufferDesc chlg_desc;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `resp_desc`

```
  SecBufferDesc chlg_desc;
  SecBufferDesc resp_desc;
  unsigned long attrs;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `response`

```
    * we have to pass a second SecBuffer to the SecBufferDesc
    * otherwise IIS will not pass the authentication (401 response).
    * Minimum suppo...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  size_t chlglen = 0;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `return`

```

  return (status == SEC_E_OK ? TRUE : FALSE);
}
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## S

### `SECBUFFER_CHANNEL_BINDINGS`

```
        chlg_desc.cBuffers++;
        chlg_buf[1].BufferType = SECBUFFER_CHANNEL_BINDINGS;
        chlg_buf[1].cbBuffer   = pkgBindings.BindingsLength...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SECBUFFER_TOKEN`

```
    chlg_desc.pBuffers     = &chlg_buf[0];
    chlg_buf[0].BufferType = SECBUFFER_TOKEN;
    chlg_buf[0].pvBuffer   = chlg;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SECBUFFER_VERSION`

```
    /* Setup the challenge "input" security buffer */
    chlg_desc.ulVersion    = SECBUFFER_VERSION;
    chlg_desc.cBuffers     = 1;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SECPKG_ATTR_ENDPOINT_BINDINGS`

```

#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
    /* ssl context comes from Schannel.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SECPKG_CRED_OUTBOUND`

```
                                         (TCHAR *)TEXT(SP_NAME_NEGOTIATE),
                                         SECPKG_CRED_OUTBOUND, NULL,
      ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SECURITY_NATIVE_DREP`

```
                                                     ISC_REQ_CONFIDENTIALITY,
                                                     0, SECURITY_NATIVE_...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SECURITY_STATUS`

```
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SEC_CHANNEL_BINDINGS`

```
    if(nego->sslContext) {
      SEC_CHANNEL_BINDINGS channelBindings;
      SecPkgContext_Bindings pkgBindings;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SEC_E_INSUFFICIENT_MEMORY`

```

    if(nego->status == (DWORD)SEC_E_INSUFFICIENT_MEMORY)
      return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SEC_E_OK`

```
  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SEC_I_COMPLETE_AND_CONTINUE`

```
  if(nego->status == SEC_I_COMPLETE_NEEDED ||
     nego->status == SEC_I_COMPLETE_AND_CONTINUE) {
    nego->status = (DWORD)s_pSecFn->CompleteAuthToke...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SEC_I_COMPLETE_NEEDED`

```

  if(nego->status == SEC_I_COMPLETE_NEEDED ||
     nego->status == SEC_I_COMPLETE_AND_CONTINUE) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SPN`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SPNEGO`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SP_NAME_NEGOTIATE`

```
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
                                              TEXT(SP_NAME_NEGOTIATE),
                       ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SSPI`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `STRERROR_LEN`

```
  if(GSS_ERROR(nego->status)) {
    char buffer[STRERROR_LEN];
    failf(data, "InitializeSecurityContext failed: %s",
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Schannel`

```
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
    /* ssl context comes from Schannel.
    * When extended protection is used in IIS server,
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SecBuffer`

```
  PSecPkgInfo SecurityPackage;
  SecBuffer chlg_buf[2];
  SecBuffer resp_buf;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SecBufferDesc`

```
  SecBuffer resp_buf;
  SecBufferDesc chlg_desc;
  SecBufferDesc resp_desc;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SecPkgContext_Bindings`

```
      SEC_CHANNEL_BINDINGS channelBindings;
      SecPkgContext_Bindings pkgBindings;
      pkgBindings.Bindings = &channelBindings;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SecurityAdvisories`

```
    * https://docs.microsoft.com/en-us/security-updates
    * /SecurityAdvisories/2009/973811
    */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `SecurityPackage`

```
{
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Setup`

```

    /* Setup the challenge "input" security buffer */
    chlg_desc.ulVersion    = SECBUFFER_VERSION;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Simple`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `second`

```
    * When extended protection is used in IIS server,
    * we have to pass a second SecBuffer to the SecBufferDesc
    * otherwise IIS will not pass ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `security`

```

  /* Query the security package for Negotiate */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `sendf`

```
#include "curl_multibyte.h"
#include "sendf.h"
#include "strerror.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `sending`

```
 * This is used to generate an already encoded SPNEGO (Negotiate) response
 * message ready for sending to the recipient.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `server`

```
  if(nego->context && nego->status == SEC_E_OK) {
    /* We finished successfully our part of authentication, but server
     * rejected it (since we ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `service`

```
 * password    [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `session`

```
 *
 * data        [in]     - The session handle.
 * user        [in]     - The username in the format User or Domain\User.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `sign`

```
  size_t chlglen = 0;
  unsigned char *chlg = NULL;
  PSecPkgInfo SecurityPackage;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `since`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `single`

```
  if(!nego->credentials) {
    /* Do we have credentials to use or are we using single sign-on? */
    if(user && *user) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `size_t`

```
  CURLcode result = CURLE_OK;
  size_t chlglen = 0;
  unsigned char *chlg = NULL;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `sizeof`

```
    /* Allocate our credentials handle */
    nego->credentials = calloc(1, sizeof(CredHandle));
    if(!nego->credentials)
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `smtp`

```
 * password    [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `specific`

```
 *
 * This is used to clean up the SPNEGO (Negotiate) specific data.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `spn`

```
/*
 * Curl_auth_is_spnego_supported()
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `ssl`

```
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
    /* ssl context comes from Schannel.
    * When extended protection is used in IIS server,
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `status`

```
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `stored`

```
 * outptr      [in/out] - The address where a pointer to newly allocated memory
 *                        holding the result will be stored upon compl...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `strerror`

```
#include "sendf.h"
#include "strerror.h"

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `struct`

```
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotiate data struct being used and modified.
...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `structure`

```
    if(user && *user) {
      /* Populate our identity structure */
      result = Curl_create_sspi_identity(user, password, &nego->identity);
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `successfully`

```
  if(nego->context && nego->status == SEC_E_OK) {
    /* We finished successfully our part of authentication, but server
     * rejected it (since we ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `such`

```
 * password    [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `supported`

```
/*
 * Curl_auth_is_spnego_supported()
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## T

### `TCHAR`

```
  /* Query the security package for Negotiate */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
                                             ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `TEXT`

```
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
                                              TEXT(SP_NAME_NEGOTIATE),
                       ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `TRUE`

```
 *
 * Returns TRUE if Negotiate is supported by Windows SSPI.
 */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `TimeStamp`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `token`

```

  if(!nego->output_token) {
    /* Query the security package for Negotiate */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `token_max`

```

    nego->token_max = SecurityPackage->cbMaxToken;

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `type`

```
 * password    [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## U

### `USE_SPNEGO`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Use`

```
 * data        [in]     - The session handle.
 * user        [in]     - The username in the format User or Domain\User.
 * password    [in]     - The ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `User`

```
 * data        [in]     - The session handle.
 * user        [in]     - The username in the format User or Domain\User.
 * password    [in]     - The ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `unsigned`

```
  size_t chlglen = 0;
  unsigned char *chlg = NULL;
  PSecPkgInfo SecurityPackage;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `updates`

```
    * Minimum supported version is Windows 7.
    * https://docs.microsoft.com/en-us/security-updates
    * /SecurityAdvisories/2009/973811
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `upon`

```
 * outptr      [in/out] - The address where a pointer to newly allocated memory
 *                        holding the result will be stored upon compl...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `urldata`

```
#include "vauth/vauth.h"
#include "urldata.h"
#include "curl_base64.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `used`

```
 *
 * This is used to evaluate if SPNEGO (Negotiate) is supported.
 *
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `user`

```
 * data        [in]     - The session handle.
 * user        [in]     - The username in the format User or Domain\User.
 * password    [in]     - The ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `username`

```
 * data        [in]     - The session handle.
 * user        [in]     - The username in the format User or Domain\User.
 * password    [in]     - The ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `using`

```
  if(!nego->credentials) {
    /* Do we have credentials to use or are we using single sign-on? */
    if(user && *user) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## V

### `valid`

```

    /* Ensure we have a valid challenge message */
    if(!chlg) {
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `variables`

```

  /* Reset any variables */
  nego->status = 0;
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `vauth`

```

#include "vauth/vauth.h"
#include "urldata.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `version`

```
    * otherwise IIS will not pass the authentication (401 response).
    * Minimum supported version is Windows 7.
    * https://docs.microsoft.com/en...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `void`

```
 */
bool Curl_auth_is_spnego_supported(void)
{
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `When`

```
    /* ssl context comes from Schannel.
    * When extended protection is used in IIS server,
    * we have to pass a second SecBuffer to the SecBuffe...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `Windows`

```
 *
 * Returns TRUE if Negotiate is supported by Windows SSPI.
 */
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `warnless`

```
#include "curl_base64.h"
#include "warnless.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `where`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `will`

```
    * we have to pass a second SecBuffer to the SecBufferDesc
    * otherwise IIS will not pass the authentication (401 response).
    * Minimum suppo...
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `with`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_sspi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_sspi_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_sspi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
