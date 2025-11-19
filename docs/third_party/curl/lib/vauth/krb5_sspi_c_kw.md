# Keywords Index: krb5_sspi.c

**Source:** `third_party/curl/lib/vauth/krb5_sspi.c`
**Total Keywords:** 338

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Acquire`

```

    /* Acquire our credentials handle */
    status = s_pSecFn->AcquireCredentialsHandle(NULL,
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `AcquireCredentialsHandle`

```
    /* Acquire our credentials handle */
    status = s_pSecFn->AcquireCredentialsHandle(NULL,
                                                (TCHAR ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Allocate`

```

    /* Allocate our response buffer */
    krb5->output_token = malloc(krb5->token_max);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Allow`

```

      /* Allow proper cleanup of the identity structure */
      krb5->p_identity = &krb5->identity;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `all`

```
 *                        is enabled.
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `already`

```
 *
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `any`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `anymore`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `appdata`

```
  size_t messagelen = 0;
  size_t appdatalen = 0;
  unsigned char *trailer = NULL;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `appdatalen`

```
  size_t messagelen = 0;
  size_t appdatalen = 0;
  unsigned char *trailer = NULL;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `append`

```

  /* If given, append the authorization identity. */

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `attrs`

```
  SECURITY_STATUS status;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `auth`

```

#include "vauth/vauth.h"
#include "urldata.h"
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `authentication`

```
 * host        [in]     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `authorization`

```
 * data    [in]     - The session handle.
 * authzid [in]     - The authorization identity if some.
 * chlg    [in]     - The optional challenge messa...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `authzid`

```
 * data    [in]     - The session handle.
 * authzid [in]     - The authorization identity if some.
 * chlg    [in]     - The optional challenge messa...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## B

### `BufferType`

```
    chlg_desc.pBuffers  = &chlg_buf;
    chlg_buf.BufferType = SECBUFFER_TOKEN;
    chlg_buf.pvBuffer   = (void *) Curl_bufref_ptr(chlg);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `being`

```
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [ou...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `bool`

```
 */
bool Curl_auth_is_gssapi_supported(void)
{
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `buffer`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `buffers`

```

  /* Free all of our local buffers */
  free(padding);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `bufref`

```
                                              const bool mutual_auth,
                                              const struct bufref *chlg,
       ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `CURLE_AUTH_ERROR`

```
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
    }
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
      infof(data, "GSSAPI handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
    }
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
    if(status != SEC_E_OK)
      return CURLE_LOGIN_DENIED;

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!krb5->spn)
      return CURLE_OUT_OF_MEMORY;
  }
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```

#if defined(CURL_DISABLE_VERBOSE_STRINGS)
  (void) data;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_auth_create_gssapi_user_message(struct Curl_easy *data,
                                              const char *userp,
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `CredHandle`

```
    /* Allocate our credentials handle */
    krb5->credentials = calloc(1, sizeof(CredHandle));
    if(!krb5->credentials)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `CtxtHandle`

```
  CURLcode result = CURLE_OK;
  CtxtHandle context;
  PSecPkgInfo SecurityPackage;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_auth_build_spn`

```
    /* Generate our SPN */
    krb5->spn = Curl_auth_build_spn(service, host, NULL);
    if(!krb5->spn)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_auth_cleanup_gssapi`

```
/*
 * Curl_auth_cleanup_gssapi()
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_auth_create_gssapi_security_message`

```
/*
 * Curl_auth_create_gssapi_security_message()
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_auth_create_gssapi_user_message`

```
/*
 * Curl_auth_create_gssapi_user_message()
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_auth_is_gssapi_supported`

```
/*
 * Curl_auth_is_gssapi_supported()
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_bufref_len`

```
  if(chlg) {
    if(!Curl_bufref_len(chlg)) {
      infof(data, "GSSAPI handshake failure (empty challenge message)");
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_bufref_memdup`

```
  if(resp_buf.cbBuffer) {
    result = Curl_bufref_memdup(out, resp_buf.pvBuffer, resp_buf.cbBuffer);
  }
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_bufref_ptr`

```
    chlg_buf.BufferType = SECBUFFER_TOKEN;
    chlg_buf.pvBuffer   = (void *) Curl_bufref_ptr(chlg);
    chlg_buf.cbBuffer   = curlx_uztoul(Curl_bufre...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_bufref_set`

```
  else if(mutual_auth)
    Curl_bufref_set(out, "", 0, NULL);
  else
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_create_sspi_identity`

```
      /* Populate our identity structure */
      result = Curl_create_sspi_identity(userp, passwdp, &krb5->identity);
      if(result)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_auth_create_gssapi_user_message(struct Curl_easy *data,
                                              const char *userp,
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_safefree`

```
  /* Free the SPN and output token */
  Curl_safefree(krb5->spn);
  Curl_safefree(krb5->output_token);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Curl_sspi_free_identity`

```
  /* Free our identity */
  Curl_sspi_free_identity(krb5->p_identity);
  krb5->p_identity = NULL;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `calloc`

```
    /* Allocate our credentials handle */
    krb5->credentials = calloc(1, sizeof(CredHandle));
    if(!krb5->credentials)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `calls`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `can`

```

  /* Process the maximum message size the server can receive */
  if(max_size > 0) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `challenge`

```
 *                        is enabled.
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `char`

```
CURLcode Curl_auth_create_gssapi_user_message(struct Curl_easy *data,
                                              const char *userp,
               ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `chlg`

```
 *                        is enabled.
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `chlg_buf`

```
  PSecPkgInfo SecurityPackage;
  SecBuffer chlg_buf;
  SecBuffer resp_buf;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `chlg_desc`

```
  SecBuffer resp_buf;
  SecBufferDesc chlg_desc;
  SecBufferDesc resp_desc;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `clean`

```

      /* Allow proper cleanup of the identity structure */
      krb5->p_identity = &krb5->identity;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `cleaned`

```
 *
 * krb5     [in/out] - The Kerberos 5 data struct being cleaned up.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `cleanup`

```

      /* Allow proper cleanup of the identity structure */
      krb5->p_identity = &krb5->identity;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `client`

```

  /* Populate the message with the security layer and client supported receive
     message size. */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `com`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `compatibility`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `const`

```
CURLcode Curl_auth_create_gssapi_user_message(struct Curl_easy *data,
                                              const char *userp,
               ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `context`

```
  CURLcode result = CURLE_OK;
  CtxtHandle context;
  PSecPkgInfo SecurityPackage;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `could`

```
    if(status != SEC_E_OK) {
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `credentials`

```

  if(!krb5->credentials) {
    /* Do we have credentials to use or are we using single sign-on? */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `curl_free`

```
  /* Return the response. */
  Curl_bufref_set(out, appdata, appdatalen, curl_free);
  return CURLE_OK;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `curl_multibyte`

```
#include "warnless.h"
#include "curl_multibyte.h"
#include "sendf.h"
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `curlx_uztoul`

```
    chlg_buf.pvBuffer   = (void *) Curl_bufref_ptr(chlg);
    chlg_buf.cbBuffer   = curlx_uztoul(Curl_bufref_len(chlg));
  }
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `current`

```
    else
      /* Use the current Windows user */
      krb5->p_identity = NULL;
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## D

### `Decrypt`

```

  /* Decrypt the inbound challenge and obtain the qop */
  status = s_pSecFn->DecryptMessage(krb5->context, &input_desc, 0, &qop);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `DecryptMessage`

```
  /* Decrypt the inbound challenge and obtain the qop */
  status = s_pSecFn->DecryptMessage(krb5->context, &input_desc, 0, &qop);
  if(status != SEC_...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `DeleteSecurityContext`

```
  if(memcmp(&context, krb5->context, sizeof(context))) {
    s_pSecFn->DeleteSecurityContext(krb5->context);

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Domain`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `data`

```
#include "vauth/vauth.h"
#include "urldata.h"
#include "warnless.h"
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `defined`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_KERBEROS5)

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## E

### `Encrypt`

```

  /* Encrypt the data */
  status = s_pSecFn->EncryptMessage(krb5->context, KERB_WRAP_NO_ENCRYPT,
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `EncryptMessage`

```
  /* Encrypt the data */
  status = s_pSecFn->EncryptMessage(krb5->context, KERB_WRAP_NO_ENCRYPT,
                                    &wrap_desc, 0);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Ensure`

```

  /* Ensure we have a valid challenge message */
  if(!Curl_bufref_len(chlg)) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Extract`

```

  /* Extract the security layer and the maximum message size */
  indata = input_buf[1].pvBuffer;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `else`

```
    }
    else
      /* Use the current Windows user */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `empty`

```
    if(!Curl_bufref_len(chlg)) {
      infof(data, "GSSAPI handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `enabled`

```
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is enabled.
 * chlg        [in]     - Optiona...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `encoded`

```
 *
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `encrypting`

```
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encrypting data, we tell th...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `encryption`

```

  /* Allocate the encryption (wrap) buffer */
  appdatalen = wrap_buf[0].cbBuffer + wrap_buf[1].cbBuffer +
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `endif`

```
  (void) data;
#endif

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `evaluate`

```
 *
 * This is used to evaluate if GSSAPI (Kerberos V5) is supported.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `expiry`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## F

### `FALSE`

```

  return (status == SEC_E_OK ? TRUE : FALSE);
}
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Flag`

```
 * host        [in]     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `For`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Free`

```
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
  }
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `FreeContextBuffer`

```
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
  }
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `FreeCredentialsHandle`

```
  if(krb5->credentials) {
    s_pSecFn->FreeCredentialsHandle(krb5->credentials);
    free(krb5->credentials);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `fail`

```
    if(status != SEC_E_OK) {
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `failf`

```
    if(status != SEC_E_OK) {
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `failure`

```
    if(!Curl_bufref_len(chlg)) {
      infof(data, "GSSAPI handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `for`

```

  /* Query the security package for Kerberos */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `format`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `free`

```
  if(!message) {
    free(trailer);

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## G

### `GSSAPI`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Generate`

```
  if(!krb5->spn) {
    /* Generate our SPN */
    krb5->spn = Curl_auth_build_spn(service, host, NULL);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Get`

```

  /* Get our response size information */
  status = s_pSecFn->QueryContextAttributes(krb5->context,
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `generate`

```
 *
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `get`

```
    if(status != SEC_E_OK) {
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `given`

```

  /* If given, append the authorization identity. */

```

[↑ Back to docs](krb5_sspi_c_docs.md)


## H

### `Holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `handle`

```
 *
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `handshake`

```
    if(!Curl_bufref_len(chlg)) {
      infof(data, "GSSAPI handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `has`

```
  if(max_size > 0) {
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encryp...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `host`

```
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - The hostname.
 * mutual_auth [in]     - Flag spe...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `hostname`

```
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - The hostname.
 * mutual_auth [in]     - Flag spe...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `hotmail`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `however`

```
  if(max_size > 0) {
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encryp...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## I

### `ISC_REQ_MUTUAL_AUTH`

```
                                               (mutual_auth ?
                                                ISC_REQ_MUTUAL_AUTH : 0),
              ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `InitializeSecurityContext`

```
  /* Generate our challenge-response message */
  status = s_pSecFn->InitializeSecurityContext(krb5->credentials,
                                    ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `identity`

```
    if(userp && *userp) {
      /* Populate our identity structure */
      result = Curl_create_sspi_identity(userp, passwdp, &krb5->identity);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `imap`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `inbound`

```

  /* Decrypt the inbound challenge and obtain the qop */
  status = s_pSecFn->DecryptMessage(krb5->context, &input_desc, 0, &qop);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `indata`

```
  SecBufferDesc wrap_desc;
  unsigned char *indata;
  unsigned long qop = 0;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `info`

```
    if(status != SEC_E_OK) {
      failf(data, "SSPI: could not get auth info");
      return CURLE_AUTH_ERROR;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `infof`

```
    if(!Curl_bufref_len(chlg)) {
      infof(data, "GSSAPI handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `information`

```

  /* Get our response size information */
  status = s_pSecFn->QueryContextAttributes(krb5->context,
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `input`

```

    /* Setup the challenge "input" security buffer */
    chlg_desc.ulVersion = SECBUFFER_VERSION;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `input_buf`

```
  unsigned char *appdata = NULL;
  SecBuffer input_buf[2];
  SecBuffer wrap_buf[3];
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `input_desc`

```
  SecBuffer wrap_buf[3];
  SecBufferDesc input_desc;
  SecBufferDesc wrap_desc;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `invalid`

```
  if(input_buf[1].cbBuffer != 4) {
    infof(data, "GSSAPI handshake failure (invalid security data)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## K

### `KERB_WRAP_NO_ENCRYPT`

```
  /* Process the security layer */
  if(!(sec_layer & KERB_WRAP_NO_ENCRYPT)) {
    infof(data, "GSSAPI handshake failure (invalid security layer)");
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Kerberos`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `kerberos5data`

```
                                              const struct bufref *chlg,
                                              struct kerberos5data *krb5,
   ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `krb5`

```
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [ou...
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `layer`

```
  unsigned long qop = 0;
  unsigned long sec_layer = 0;
  unsigned long max_size = 0;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `local`

```

  /* Free all of our local buffers */
  free(padding);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `long`

```
  SECURITY_STATUS status;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## M

### `Mechanism`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `malloc`

```
    /* Allocate our response buffer */
    krb5->output_token = malloc(krb5->token_max);
    if(!krb5->output_token)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `max_size`

```
  unsigned long sec_layer = 0;
  unsigned long max_size = 0;
  SecPkgContext_Sizes sizes;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `maximum`

```

  /* Extract the security layer and the maximum message size */
  indata = input_buf[1].pvBuffer;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `memcmp`

```

  if(memcmp(&context, krb5->context, sizeof(context))) {
    s_pSecFn->DeleteSecurityContext(krb5->context);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `memcpy`

```

    memcpy(krb5->context, &context, sizeof(context));
  }
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `message`

```
/*
 * Curl_auth_create_gssapi_user_message()
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `messagelen`

```
  size_t offset = 0;
  size_t messagelen = 0;
  size_t appdatalen = 0;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `modified`

```
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [ou...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `mutual`

```
 * host        [in]     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `mutual_auth`

```
 * host        [in]     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## N

### `NULL`

```
    /* Generate our SPN */
    krb5->spn = Curl_auth_build_spn(service, host, NULL);
    if(!krb5->spn)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `None`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Not`

```

  /* Not 4 octets long so fail as per RFC4752 Section 3.1 */
  if(input_buf[1].cbBuffer != 4) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `new`

```

    /* Allocate our new context handle */
    krb5->context = calloc(1, sizeof(CtxtHandle));
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `not`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## O

### `Optional`

```
 *                        is enabled.
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `obtain`

```

  /* Decrypt the inbound challenge and obtain the qop */
  status = s_pSecFn->DecryptMessage(krb5->context, &input_desc, 0, &qop);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `octets`

```

  /* Not 4 octets long so fail as per RFC4752 Section 3.1 */
  if(input_buf[1].cbBuffer != 4) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `offset`

```
{
  size_t offset = 0;
  size_t messagelen = 0;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `one`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `optional`

```
 * authzid [in]     - The authorization identity if some.
 * chlg    [in]     - The optional challenge message.
 * krb5    [in/out] - The Kerberos 5 d...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `our`

```
  if(!krb5->spn) {
    /* Generate our SPN */
    krb5->spn = Curl_auth_build_spn(service, host, NULL);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `out`

```
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [ou...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `output`

```

  if(!krb5->output_token) {
    /* Query the security package for Kerberos */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `output_token`

```

  if(!krb5->output_token) {
    /* Query the security package for Kerberos */
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## P

### `PSecPkgInfo`

```
{
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Parameters`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Populate`

```
    if(userp && *userp) {
      /* Populate our identity structure */
      result = Curl_create_sspi_identity(userp, passwdp, &krb5->identity);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Process`

```

  /* Process the security layer */
  if(!(sec_layer & KERB_WRAP_NO_ENCRYPT)) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `p_identity`

```
      /* Allow proper cleanup of the identity structure */
      krb5->p_identity = &krb5->identity;
    }
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `package`

```

  /* Query the security package for Kerberos */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `padding`

```
  unsigned char *message = NULL;
  unsigned char *padding = NULL;
  unsigned char *appdata = NULL;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `passwdp`

```
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The user's password.
 * service     [in]     - The...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `password`

```
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The user's password.
 * service     [in]     - The...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `pop`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `proper`

```

      /* Allow proper cleanup of the identity structure */
      krb5->p_identity = &krb5->identity;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## Q

### `Query`

```

  /* Query the security package for Kerberos */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `QueryContextAttributes`

```
  /* Get our response size information */
  status = s_pSecFn->QueryContextAttributes(krb5->context,
                                            SECPK...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `QuerySecurityPackageInfo`

```
  /* Query the security package for Kerberos */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
                                              ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `qop`

```
  unsigned char *indata;
  unsigned long qop = 0;
  unsigned long sec_layer = 0;
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## R

### `RFC4752`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Release`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Reset`

```

  /* Reset any variables */
  krb5->token_max = 0;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Return`

```
 *
 * Returns TRUE if Kerberos V5 is supported by Windows SSPI.
 */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Returns`

```
 *
 * Returns TRUE if Kerberos V5 is supported by Windows SSPI.
 */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `ready`

```
 *
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `recipient`

```
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `require`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `required`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `resp_buf`

```
  SecBuffer chlg_buf;
  SecBuffer resp_buf;
  SecBufferDesc chlg_desc;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `resp_desc`

```
  SecBufferDesc chlg_desc;
  SecBufferDesc resp_desc;
  SECURITY_STATUS status;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `response`

```

    /* Allocate our response buffer */
    krb5->output_token = malloc(krb5->token_max);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `result`

```
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [out]    - The result storage.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `return`

```

  return (status == SEC_E_OK ? TRUE : FALSE);
}
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## S

### `SASL`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SECBUFFER_DATA`

```
  input_buf[0].cbBuffer = curlx_uztoul(Curl_bufref_len(chlg));
  input_buf[1].BufferType = SECBUFFER_DATA;
  input_buf[1].pvBuffer = NULL;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SECBUFFER_PADDING`

```
  wrap_buf[1].cbBuffer   = curlx_uztoul(messagelen);
  wrap_buf[2].BufferType = SECBUFFER_PADDING;
  wrap_buf[2].pvBuffer   = padding;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SECBUFFER_STREAM`

```
  input_desc.pBuffers = input_buf;
  input_buf[0].BufferType = SECBUFFER_STREAM;
  input_buf[0].pvBuffer = (void *) Curl_bufref_ptr(chlg);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SECBUFFER_TOKEN`

```
    chlg_desc.pBuffers  = &chlg_buf;
    chlg_buf.BufferType = SECBUFFER_TOKEN;
    chlg_buf.pvBuffer   = (void *) Curl_bufref_ptr(chlg);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SECBUFFER_VERSION`

```
    /* Setup the challenge "input" security buffer */
    chlg_desc.ulVersion = SECBUFFER_VERSION;
    chlg_desc.cBuffers  = 1;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SECPKG_ATTR_SIZES`

```
  status = s_pSecFn->QueryContextAttributes(krb5->context,
                                            SECPKG_ATTR_SIZES,
                            ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SECPKG_CRED_OUTBOUND`

```
                                                TEXT(SP_NAME_KERBEROS),
                                                SECPKG_CRED_OUTBOUND, NULL,
  ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SECURITY_NATIVE_DREP`

```
                                                ISC_REQ_MUTUAL_AUTH : 0),
                                               0, SECURITY_NATIVE_DREP,
    ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SECURITY_STATUS`

```
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SEC_E_INSUFFICIENT_MEMORY`

```

  if(status == SEC_E_INSUFFICIENT_MEMORY)
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SEC_E_OK`

```
  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SEC_I_CONTINUE_NEEDED`

```

  if(status != SEC_E_OK && status != SEC_I_CONTINUE_NEEDED)
    return CURLE_AUTH_ERROR;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SPN`

```
  if(!krb5->spn) {
    /* Generate our SPN */
    krb5->spn = Curl_auth_build_spn(service, host, NULL);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SP_NAME_KERBEROS`

```
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
                                              TEXT(SP_NAME_KERBEROS),
                        ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SSPI`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_KERBEROS5)

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SecBuffer`

```
  PSecPkgInfo SecurityPackage;
  SecBuffer chlg_buf;
  SecBuffer resp_buf;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SecBufferDesc`

```
  SecBuffer resp_buf;
  SecBufferDesc chlg_desc;
  SecBufferDesc resp_desc;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SecPkgContext_Sizes`

```
  unsigned long max_size = 0;
  SecPkgContext_Sizes sizes;
  SECURITY_STATUS status;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Section`

```

  /* Not 4 octets long so fail as per RFC4752 Section 3.1 */
  if(input_buf[1].cbBuffer != 4) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `SecurityPackage`

```
{
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Setup`

```

    /* Setup the challenge "input" security buffer */
    chlg_desc.ulVersion = SECBUFFER_VERSION;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Steve`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `sec_layer`

```
  unsigned long qop = 0;
  unsigned long sec_layer = 0;
  unsigned long max_size = 0;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `security`

```

  /* Query the security package for Kerberos */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `sendf`

```
#include "curl_multibyte.h"
#include "sendf.h"

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `sending`

```
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `server`

```

  /* Process the maximum message size the server can receive */
  if(max_size > 0) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `service`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `session`

```
 *
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `sign`

```
  SECURITY_STATUS status;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `single`

```
  if(!krb5->credentials) {
    /* Do we have credentials to use or are we using single sign-on? */
    if(userp && *userp) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `size`

```
    /* Allocate our credentials handle */
    krb5->credentials = calloc(1, sizeof(CredHandle));
    if(!krb5->credentials)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `size_t`

```
{
  size_t offset = 0;
  size_t messagelen = 0;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `sizeof`

```
    /* Allocate our credentials handle */
    krb5->credentials = calloc(1, sizeof(CredHandle));
    if(!krb5->credentials)
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `sizes`

```
  unsigned long max_size = 0;
  SecPkgContext_Sizes sizes;
  SECURITY_STATUS status;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `smtp`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `some`

```
 * data    [in]     - The session handle.
 * authzid [in]     - The authorization identity if some.
 * chlg    [in]     - The optional challenge messa...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `specific`

```
 *
 * This is used to clean up the GSSAPI (Kerberos V5) specific data.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `specifying`

```
 * host        [in]     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `spn`

```

  if(!krb5->spn) {
    /* Generate our SPN */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `status`

```
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `steve_holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `storage`

```
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [out]    - The result storage.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `strlen`

```
  if(authzid)
    messagelen += strlen(authzid);
  message = malloc(messagelen);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `struct`

```
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [ou...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `structure`

```
    if(userp && *userp) {
      /* Populate our identity structure */
      result = Curl_create_sspi_identity(userp, passwdp, &krb5->identity);
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `such`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `support`

```
/*
 * Curl_auth_is_gssapi_supported()
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `supported`

```
/*
 * Curl_auth_is_gssapi_supported()
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `supports`

```
  if(max_size > 0) {
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encryp...
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## T

### `TCHAR`

```
  /* Query the security package for Kerberos */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
                                              ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `TEXT`

```
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *)
                                              TEXT(SP_NAME_KERBEROS),
                        ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `TRUE`

```
 *
 * Returns TRUE if Kerberos V5 is supported by Windows SSPI.
 */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `TimeStamp`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `tell`

```
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encrypting data, we tell th...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `token`

```
 *
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `token_max`

```

    krb5->token_max = SecurityPackage->cbMaxToken;

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `told`

```
  if(max_size > 0) {
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encryp...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `trailer`

```
  size_t appdatalen = 0;
  unsigned char *trailer = NULL;
  unsigned char *message = NULL;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `type`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## U

### `USE_KERBEROS5`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_KERBEROS5)

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `USE_WINDOWS_SSPI`

```

#if defined(USE_WINDOWS_SSPI) && defined(USE_KERBEROS5)

```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Use`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `User`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `unless`

```
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encrypting data, we tell th...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `unsigned`

```
  SECURITY_STATUS status;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `urldata`

```
#include "vauth/vauth.h"
#include "urldata.h"
#include "warnless.h"
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `used`

```
 *
 * This is used to evaluate if GSSAPI (Kerberos V5) is supported.
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `user`

```
/*
 * Curl_auth_create_gssapi_user_message()
 *
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `username`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `userp`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `using`

```
  if(!krb5->credentials) {
    /* Do we have credentials to use or are we using single sign-on? */
    if(userp && *userp) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## V

### `valid`

```

  /* Ensure we have a valid challenge message */
  if(!Curl_bufref_len(chlg)) {
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `variables`

```

  /* Reset any variables */
  krb5->token_max = 0;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `vauth`

```

#include "vauth/vauth.h"
#include "urldata.h"
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `void`

```
 */
bool Curl_auth_is_gssapi_supported(void)
{
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `Windows`

```
 *
 * Returns TRUE if Kerberos V5 is supported by Windows SSPI.
 */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `warnless`

```
#include "urldata.h"
#include "warnless.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `whether`

```
 * host        [in]     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `with`

```

  /* Populate the message with the security layer and client supported receive
     message size. */
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `wrap`

```
  SecBuffer input_buf[2];
  SecBuffer wrap_buf[3];
  SecBufferDesc input_desc;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `wrap_buf`

```
  SecBuffer input_buf[2];
  SecBuffer wrap_buf[3];
  SecBufferDesc input_desc;
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `wrap_desc`

```
  SecBufferDesc input_desc;
  SecBufferDesc wrap_desc;
  unsigned char *indata;
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_sspi_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_sspi_c_docs.md)


## Z

### `zero`

```
       we do not require one unless we are encrypting data, we tell the server
       our receive buffer is zero. */
    max_size = 0;
```

[↑ Back to docs](krb5_sspi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
