# Keywords Index: ntlm_sspi.c

**Source:** `third_party/curl/lib/vauth/ntlm_sspi.c`
**Total Keywords:** 295

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Acquire`

```

  /* Acquire our credentials handle */
  status = s_pSecFn->AcquireCredentialsHandle(NULL,
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `AcquireCredentialsHandle`

```
  /* Acquire our credentials handle */
  status = s_pSecFn->AcquireCredentialsHandle(NULL,
                                              (TCHAR *) TEX...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Allocate`

```

  /* Allocate our output buffer */
  ntlm->output_token = malloc(ntlm->token_max);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Allow`

```

    /* Allow proper cleanup of the identity structure */
    ntlm->p_identity = &ntlm->identity;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `already`

```
 *
 * This is used to generate an already encoded NTLM type-1 message ready for
 * sending to the recipient.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `any`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `anymore`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `attrs`

```
  SECURITY_STATUS status;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `auth`

```

#include "vauth/vauth.h"
#include "urldata.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `authentication`

```
  * we have to pass a second SecBuffer to the SecBufferDesc
  * otherwise IIS will not pass the authentication (401 response).
  * Minimum supported v...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## B

### `Bindings`

```
  if(ntlm->sslContext) {
    SEC_CHANNEL_BINDINGS channelBindings;
    SecPkgContext_Bindings pkgBindings;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `BindingsLength`

```
      type_2_bufs[1].BufferType = SECBUFFER_CHANNEL_BINDINGS;
      type_2_bufs[1].cbBuffer = pkgBindings.BindingsLength;
      type_2_bufs[1].pvBuffe...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `BufferType`

```
  type_1_desc.pBuffers  = &type_1_buf;
  type_1_buf.BufferType = SECBUFFER_TOKEN;
  type_1_buf.pvBuffer   = ntlm->output_token;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `being`

```
 * host    [in]     - The hostname.
 * ntlm    [in/out] - The NTLM data struct being used and modified.
 * out     [out]    - The result storage.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `bool`

```
 */
bool Curl_auth_is_ntlm_supported(void)
{
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `buffer`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `bufref`

```
                                             struct ntlmdata *ntlm,
                                             struct bufref *out)
{
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `CURLE_AUTH_ERROR`

```
    failf(data, "SSPI: could not get auth info");
    return CURLE_AUTH_ERROR;
  }
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
    infof(data, "NTLM handshake failure (empty type-2 message)");
    return CURLE_BAD_CONTENT_ENCODING;
  }
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
  if(status != SEC_E_OK)
    return CURLE_LOGIN_DENIED;

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ntlm->output_token)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
{
#if defined(CURL_DISABLE_VERBOSE_STRINGS)
  (void) data;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_auth_create_ntlm_type1_message(struct Curl_easy *data,
                                             const char *userp,
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Clean`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `CompleteAuthToken`

```
    status == SEC_I_COMPLETE_AND_CONTINUE)
    s_pSecFn->CompleteAuthToken(ntlm->context, &type_1_desc);
  else if(status == SEC_E_INSUFFICIENT_MEMORY...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `CredHandle`

```
  /* Allocate our credentials handle */
  ntlm->credentials = calloc(1, sizeof(CredHandle));
  if(!ntlm->credentials)
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `CtxtHandle`

```
  /* Allocate our new context handle */
  ntlm->context = calloc(1, sizeof(CtxtHandle));
  if(!ntlm->context)
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_auth_build_spn`

```

  ntlm->spn = Curl_auth_build_spn(service, host, NULL);
  if(!ntlm->spn)
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_auth_cleanup_ntlm`

```
  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_auth_create_ntlm_type1_message`

```
/*
 * Curl_auth_create_ntlm_type1_message()
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_auth_create_ntlm_type3_message`

```
/*
* Curl_auth_create_ntlm_type3_message()
 * Curl_auth_create_ntlm_type3_message()
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_auth_decode_ntlm_type2_message`

```
/*
 * Curl_auth_decode_ntlm_type2_message()
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_auth_is_ntlm_supported`

```
/*
 * Curl_auth_is_ntlm_supported()
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_bufref_len`

```
  /* Ensure we have a valid type-2 message */
  if(!Curl_bufref_len(type2)) {
    infof(data, "NTLM handshake failure (empty type-2 message)");
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_bufref_memdup`

```
  /* Return the response. */
  result = Curl_bufref_memdup(out, ntlm->output_token, type_3_buf.cbBuffer);
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_bufref_ptr`

```
  /* Store the challenge for later use */
  ntlm->input_token = Curl_memdup0((const char *)Curl_bufref_ptr(type2),
                                   ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_bufref_set`

```
  /* Return the response. */
  Curl_bufref_set(out, ntlm->output_token, type_1_buf.cbBuffer, NULL);
  return CURLE_OK;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_create_sspi_identity`

```
    /* Populate our identity structure */
    result = Curl_create_sspi_identity(userp, passwdp, &ntlm->identity);
    if(result)
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_auth_create_ntlm_type1_message(struct Curl_easy *data,
                                             const char *userp,
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_memdup0`

```
  /* Store the challenge for later use */
  ntlm->input_token = Curl_memdup0((const char *)Curl_bufref_ptr(type2),
                                   ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_safefree`

```
  /* Free the input and output tokens */
  Curl_safefree(ntlm->input_token);
  Curl_safefree(ntlm->output_token);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Curl_sspi_free_identity`

```
  /* Free our identity */
  Curl_sspi_free_identity(ntlm->p_identity);
  ntlm->p_identity = NULL;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `calloc`

```
  /* Allocate our credentials handle */
  ntlm->credentials = calloc(1, sizeof(CredHandle));
  if(!ntlm->credentials)
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `calls`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `challenge`

```

  /* Store the challenge for later use */
  ntlm->input_token = Curl_memdup0((const char *)Curl_bufref_ptr(type2),
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `char`

```
CURLcode Curl_auth_create_ntlm_type1_message(struct Curl_easy *data,
                                             const char *userp,
                 ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `clean`

```
  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `cleaned`

```
 *
 * ntlm    [in/out] - The NTLM data struct being cleaned up.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `cleanup`

```
  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `com`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `comes`

```
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
  /* ssl context comes from schannel.
  * When extended protection is used in IIS server,
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `compatibility`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `const`

```
CURLcode Curl_auth_create_ntlm_type1_message(struct Curl_easy *data,
                                             const char *userp,
                 ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `context`

```

  /* Allocate our new context handle */
  ntlm->context = calloc(1, sizeof(CtxtHandle));
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `could`

```
  if(status != SEC_E_OK) {
    failf(data, "SSPI: could not get auth info");
    return CURLE_AUTH_ERROR;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `credentials`

```

  /* Allocate our credentials handle */
  ntlm->credentials = calloc(1, sizeof(CredHandle));
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `curl_multibyte`

```
#include "warnless.h"
#include "curl_multibyte.h"
#include "sendf.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `curl_ntlm_core`

```
#include "urldata.h"
#include "curl_ntlm_core.h"
#include "warnless.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `curlx_uztoul`

```
  type_1_buf.pvBuffer   = ntlm->output_token;
  type_1_buf.cbBuffer   = curlx_uztoul(ntlm->token_max);

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `current`

```
  else
    /* Use the current Windows user */
    ntlm->p_identity = NULL;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `DeleteSecurityContext`

```
  if(ntlm->context) {
    s_pSecFn->DeleteSecurityContext(ntlm->context);
    free(ntlm->context);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Domain`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `data`

```
#include "vauth/vauth.h"
#include "urldata.h"
#include "curl_ntlm_core.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `decode`

```
/*
 * Curl_auth_decode_ntlm_type2_message()
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `defaults`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `defined`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_NTLM)

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## E

### `Ensure`

```

  /* Ensure we have a valid type-2 message */
  if(!Curl_bufref_len(type2)) {
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `else`

```
  }
  else
    /* Use the current Windows user */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `empty`

```
  if(!Curl_bufref_len(type2)) {
    infof(data, "NTLM handshake failure (empty type-2 message)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `encoded`

```
 *
 * This is used to generate an already encoded NTLM type-1 message ready for
 * sending to the recipient.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `endif`

```
  (void) data;
#endif

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `evaluate`

```
 *
 * This is used to evaluate if NTLM is supported.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `expiry`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `extended`

```
  /* ssl context comes from schannel.
  * When extended protection is used in IIS server,
  * we have to pass a second SecBuffer to the SecBufferDesc
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## F

### `FALSE`

```

  return (status == SEC_E_OK ? TRUE : FALSE);
}
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `For`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Free`

```
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
  }
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `FreeContextBuffer`

```
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
  }
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `FreeCredentialsHandle`

```
  if(ntlm->credentials) {
    s_pSecFn->FreeCredentialsHandle(ntlm->credentials);
    free(ntlm->credentials);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `failf`

```
  if(status != SEC_E_OK) {
    failf(data, "SSPI: could not get auth info");
    return CURLE_AUTH_ERROR;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `failure`

```
  if(!Curl_bufref_len(type2)) {
    infof(data, "NTLM handshake failure (empty type-2 message)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `for`

```

  /* Query the security package for NTLM */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_NTLM),
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `format`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `former`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `free`

```
    s_pSecFn->DeleteSecurityContext(ntlm->context);
    free(ntlm->context);
    ntlm->context = NULL;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `from`

```
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
  /* ssl context comes from schannel.
  * When extended protection is used in IIS server,
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## G

### `Generate`

```

  /* Generate our type-1 message */
  status = s_pSecFn->InitializeSecurityContext(ntlm->credentials, NULL,
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `generate`

```
 *
 * This is used to generate an already encoded NTLM type-1 message ready for
 * sending to the recipient.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `get`

```
  if(status != SEC_E_OK) {
    failf(data, "SSPI: could not get auth info");
    return CURLE_AUTH_ERROR;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## H

### `handle`

```
 *
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `handshake`

```
  if(!Curl_bufref_len(type2)) {
    infof(data, "NTLM handshake failure (empty type-2 message)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `host`

```
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
 * ntlm    [in/out] - The NTLM data struct...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `hostname`

```
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
 * ntlm    [in/out] - The NTLM data struct...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## I

### `IIS`

```
  /* ssl context comes from schannel.
  * When extended protection is used in IIS server,
  * we have to pass a second SecBuffer to the SecBufferDesc
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `InitializeSecurityContext`

```
  /* Generate our type-1 message */
  status = s_pSecFn->InitializeSecurityContext(ntlm->credentials, NULL,
                                          ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `identity`

```

    /* Populate our identity structure */
    result = Curl_create_sspi_identity(userp, passwdp, &ntlm->identity);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `ifdef`

```

#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
  /* ssl context comes from schannel.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `imap`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `info`

```
  if(status != SEC_E_OK) {
    failf(data, "SSPI: could not get auth info");
    return CURLE_AUTH_ERROR;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `infof`

```
  if(!Curl_bufref_len(type2)) {
    infof(data, "NTLM handshake failure (empty type-2 message)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `initialise`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `input`

```
  /* Store the challenge for later use */
  ntlm->input_token = Curl_memdup0((const char *)Curl_bufref_ptr(type2),
                                   ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `input_token`

```
  /* Store the challenge for later use */
  ntlm->input_token = Curl_memdup0((const char *)Curl_bufref_ptr(type2),
                                   ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `input_token_len`

```
    return CURLE_OUT_OF_MEMORY;
  ntlm->input_token_len = Curl_bufref_len(type2);

```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `later`

```

  /* Store the challenge for later use */
  ntlm->input_token = Curl_memdup0((const char *)Curl_bufref_ptr(type2),
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `leftovers`

```

  /* Clean up any former leftovers and initialise to defaults */
  Curl_auth_cleanup_ntlm(ntlm);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `long`

```
  SECURITY_STATUS status;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## M

### `Minimum`

```
  * otherwise IIS will not pass the authentication (401 response).
  * Minimum supported version is Windows 7.
  * https://docs.microsoft.com/en-us/se...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `malloc`

```
  /* Allocate our output buffer */
  ntlm->output_token = malloc(ntlm->token_max);
  if(!ntlm->output_token)
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `message`

```
/*
 * Curl_auth_create_ntlm_type1_message()
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `microsoft`

```
  * Minimum supported version is Windows 7.
  * https://docs.microsoft.com/en-us/security-updates
  * /SecurityAdvisories/2009/973811
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `modified`

```
 * host    [in]     - The hostname.
 * ntlm    [in/out] - The NTLM data struct being used and modified.
 * out     [out]    - The result storage.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## N

### `NTLM`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_NTLM)

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `NULL`

```
    /* Use the current Windows user */
    ntlm->p_identity = NULL;

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `None`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `new`

```

  /* Allocate our new context handle */
  ntlm->context = calloc(1, sizeof(CtxtHandle));
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `not`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `ntlm`

```
#include "urldata.h"
#include "curl_ntlm_core.h"
#include "warnless.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `ntlmdata`

```
                                             const char *host,
                                             struct ntlmdata *ntlm,
                   ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## O

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `otherwise`

```
  * we have to pass a second SecBuffer to the SecBufferDesc
  * otherwise IIS will not pass the authentication (401 response).
  * Minimum supported v...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `our`

```

  /* Allocate our output buffer */
  ntlm->output_token = malloc(ntlm->token_max);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `out`

```
 * host    [in]     - The hostname.
 * ntlm    [in/out] - The NTLM data struct being used and modified.
 * out     [out]    - The result storage.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `output`

```

  /* Allocate our output buffer */
  ntlm->output_token = malloc(ntlm->token_max);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `output_token`

```
  /* Allocate our output buffer */
  ntlm->output_token = malloc(ntlm->token_max);
  if(!ntlm->output_token)
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## P

### `PSecPkgInfo`

```
{
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Parameters`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Populate`

```

    /* Populate our identity structure */
    result = Curl_create_sspi_identity(userp, passwdp, &ntlm->identity);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `p_identity`

```
    /* Allow proper cleanup of the identity structure */
    ntlm->p_identity = &ntlm->identity;
  }
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `package`

```

  /* Query the security package for NTLM */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_NTLM),
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `pass`

```
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's password.
 * service [in]     - The service typ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `passwdp`

```
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's password.
 * service [in]     - The service typ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `password`

```
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's password.
 * service [in]     - The service typ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `pop`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `proper`

```

    /* Allow proper cleanup of the identity structure */
    ntlm->p_identity = &ntlm->identity;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `protection`

```
  /* ssl context comes from schannel.
  * When extended protection is used in IIS server,
  * we have to pass a second SecBuffer to the SecBufferDesc
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## Q

### `Query`

```

  /* Query the security package for NTLM */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_NTLM),
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `QueryContextAttributes`

```
    pkgBindings.Bindings = &channelBindings;
    status = s_pSecFn->QueryContextAttributes(
      ntlm->sslContext,
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `QuerySecurityPackageInfo`

```
  /* Query the security package for NTLM */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_NTLM),
                              ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## R

### `Release`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Reset`

```

  /* Reset any variables */
  ntlm->token_max = 0;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Return`

```
 *
 * Returns TRUE if NTLM is supported by Windows SSPI.
 */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Returns`

```
 *
 * Returns TRUE if NTLM is supported by Windows SSPI.
 */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `ready`

```
 *
 * This is used to generate an already encoded NTLM type-1 message ready for
 * sending to the recipient.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `recipient`

```
 * This is used to generate an already encoded NTLM type-1 message ready for
 * sending to the recipient.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `required`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `response`

```

  /* Return the response. */
  Curl_bufref_set(out, ntlm->output_token, type_1_buf.cbBuffer, NULL);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `result`

```
 * ntlm    [in/out] - The NTLM data struct being used and modified.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `return`

```

  return (status == SEC_E_OK ? TRUE : FALSE);
}
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## S

### `SECBUFFER_CHANNEL_BINDINGS`

```
      type_2_desc.cBuffers++;
      type_2_bufs[1].BufferType = SECBUFFER_CHANNEL_BINDINGS;
      type_2_bufs[1].cbBuffer = pkgBindings.BindingsLength...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SECBUFFER_TOKEN`

```
  type_1_desc.pBuffers  = &type_1_buf;
  type_1_buf.BufferType = SECBUFFER_TOKEN;
  type_1_buf.pvBuffer   = ntlm->output_token;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SECBUFFER_VERSION`

```
  /* Setup the type-1 "output" security buffer */
  type_1_desc.ulVersion = SECBUFFER_VERSION;
  type_1_desc.cBuffers  = 1;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SECPKG_ATTR_ENDPOINT_BINDINGS`

```

#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
  /* ssl context comes from schannel.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SECPKG_CRED_OUTBOUND`

```
                                              (TCHAR *) TEXT(SP_NAME_NTLM),
                                              SECPKG_CRED_OUTBOUND, NULL,
...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SECURITY_NETWORK_DREP`

```
                                               ntlm->spn,
                                               0, 0, SECURITY_NETWORK_DREP,
                ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SECURITY_STATUS`

```
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SEC_CHANNEL_BINDINGS`

```
  if(ntlm->sslContext) {
    SEC_CHANNEL_BINDINGS channelBindings;
    SecPkgContext_Bindings pkgBindings;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SEC_E_INSUFFICIENT_MEMORY`

```
    s_pSecFn->CompleteAuthToken(ntlm->context, &type_1_desc);
  else if(status == SEC_E_INSUFFICIENT_MEMORY)
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SEC_E_OK`

```
  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SEC_I_COMPLETE_AND_CONTINUE`

```
  if(status == SEC_I_COMPLETE_NEEDED ||
    status == SEC_I_COMPLETE_AND_CONTINUE)
    s_pSecFn->CompleteAuthToken(ntlm->context, &type_1_desc);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SEC_I_COMPLETE_NEEDED`

```
                                               &attrs, &expiry);
  if(status == SEC_I_COMPLETE_NEEDED ||
    status == SEC_I_COMPLETE_AND_CONTINUE)
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SEC_I_CONTINUE_NEEDED`

```
    return CURLE_OUT_OF_MEMORY;
  else if(status != SEC_E_OK && status != SEC_I_CONTINUE_NEEDED)
    return CURLE_AUTH_ERROR;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SP_NAME_NTLM`

```
  /* Query the security package for NTLM */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_NTLM),
                              ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SSPI`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_NTLM)

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SecBuffer`

```
  PSecPkgInfo SecurityPackage;
  SecBuffer type_1_buf;
  SecBufferDesc type_1_desc;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SecBufferDesc`

```
  SecBuffer type_1_buf;
  SecBufferDesc type_1_desc;
  SECURITY_STATUS status;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SecPkgContext_Bindings`

```
    SEC_CHANNEL_BINDINGS channelBindings;
    SecPkgContext_Bindings pkgBindings;
    pkgBindings.Bindings = &channelBindings;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SecurityAdvisories`

```
  * https://docs.microsoft.com/en-us/security-updates
  * /SecurityAdvisories/2009/973811
  */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `SecurityPackage`

```
{
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Setup`

```

  /* Setup the type-1 "output" security buffer */
  type_1_desc.ulVersion = SECBUFFER_VERSION;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Status`

```
  if(status != SEC_E_OK) {
    infof(data, "NTLM handshake failure (type-3 message): Status=%lx",
          status);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Store`

```

  /* Store the challenge for later use */
  ntlm->input_token = Curl_memdup0((const char *)Curl_bufref_ptr(type2),
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `schannel`

```
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
  /* ssl context comes from schannel.
  * When extended protection is used in IIS server,
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `second`

```
  * When extended protection is used in IIS server,
  * we have to pass a second SecBuffer to the SecBufferDesc
  * otherwise IIS will not pass the au...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `security`

```

  /* Query the security package for NTLM */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_NTLM),
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `sendf`

```
#include "curl_multibyte.h"
#include "sendf.h"
#include "strdup.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `sending`

```
 * This is used to generate an already encoded NTLM type-1 message ready for
 * sending to the recipient.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `server`

```
  /* ssl context comes from schannel.
  * When extended protection is used in IIS server,
  * we have to pass a second SecBuffer to the SecBufferDesc
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `service`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `session`

```
 *
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `sizeof`

```
  /* Allocate our credentials handle */
  ntlm->credentials = calloc(1, sizeof(CredHandle));
  if(!ntlm->credentials)
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `smtp`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `specific`

```
 *
 * This is used to clean up the NTLM specific data.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `spn`

```

  ntlm->spn = Curl_auth_build_spn(service, host, NULL);
  if(!ntlm->spn)
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `ssl`

```
#ifdef SECPKG_ATTR_ENDPOINT_BINDINGS
  /* ssl context comes from schannel.
  * When extended protection is used in IIS server,
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `status`

```
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `storage`

```
 * ntlm    [in/out] - The NTLM data struct being used and modified.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `strdup`

```
#include "sendf.h"
#include "strdup.h"

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `struct`

```
 * host    [in]     - The hostname.
 * ntlm    [in/out] - The NTLM data struct being used and modified.
 * out     [out]    - The result storage.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `structure`

```

    /* Populate our identity structure */
    result = Curl_create_sspi_identity(userp, passwdp, &ntlm->identity);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `such`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * host    [in]     - The hostname.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `supported`

```
/*
 * Curl_auth_is_ntlm_supported()
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## T

### `TCHAR`

```
  /* Query the security package for NTLM */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_NTLM),
                              ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `TEXT`

```
  /* Query the security package for NTLM */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_NTLM),
                              ...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `TRUE`

```
 *
 * Returns TRUE if NTLM is supported by Windows SSPI.
 */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `TimeStamp`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `token_max`

```

  ntlm->token_max = SecurityPackage->cbMaxToken;

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `tokens`

```

  /* Free the input and output tokens */
  Curl_safefree(ntlm->input_token);
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `type`

```
/*
 * Curl_auth_create_ntlm_type1_message()
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `type2`

```
/*
 * Curl_auth_decode_ntlm_type2_message()
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `type_1_buf`

```
  PSecPkgInfo SecurityPackage;
  SecBuffer type_1_buf;
  SecBufferDesc type_1_desc;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `type_1_desc`

```
  SecBuffer type_1_buf;
  SecBufferDesc type_1_desc;
  SECURITY_STATUS status;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `type_2_bufs`

```
  CURLcode result = CURLE_OK;
  SecBuffer type_2_bufs[2];
  SecBuffer type_3_buf;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `type_2_desc`

```
  SecBuffer type_3_buf;
  SecBufferDesc type_2_desc;
  SecBufferDesc type_3_desc;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `type_3_buf`

```
  SecBuffer type_2_bufs[2];
  SecBuffer type_3_buf;
  SecBufferDesc type_2_desc;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `type_3_desc`

```
  SecBufferDesc type_2_desc;
  SecBufferDesc type_3_desc;
  SECURITY_STATUS status;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## U

### `USE_NTLM`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_NTLM)

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_NTLM)

```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Use`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `User`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `unsigned`

```
  SECURITY_STATUS status;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `updates`

```
  * Minimum supported version is Windows 7.
  * https://docs.microsoft.com/en-us/security-updates
  * /SecurityAdvisories/2009/973811
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `urldata`

```
#include "vauth/vauth.h"
#include "urldata.h"
#include "curl_ntlm_core.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `used`

```
 *
 * This is used to evaluate if NTLM is supported.
 *
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `user`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `username`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `userp`

```
 * data    [in]     - The session handle.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's passw...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## V

### `valid`

```

  /* Ensure we have a valid type-2 message */
  if(!Curl_bufref_len(type2)) {
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `variables`

```

  /* Reset any variables */
  ntlm->token_max = 0;
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `vauth`

```

#include "vauth/vauth.h"
#include "urldata.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `version`

```
  * otherwise IIS will not pass the authentication (401 response).
  * Minimum supported version is Windows 7.
  * https://docs.microsoft.com/en-us/se...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `void`

```
 */
bool Curl_auth_is_ntlm_supported(void)
{
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `When`

```
  /* ssl context comes from schannel.
  * When extended protection is used in IIS server,
  * we have to pass a second SecBuffer to the SecBufferDesc
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `Windows`

```
 *
 * Returns TRUE if NTLM is supported by Windows SSPI.
 */
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `warnless`

```
#include "curl_ntlm_core.h"
#include "warnless.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `will`

```
  * we have to pass a second SecBuffer to the SecBufferDesc
  * otherwise IIS will not pass the authentication (401 response).
  * Minimum supported v...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](ntlm_sspi_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](ntlm_sspi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
