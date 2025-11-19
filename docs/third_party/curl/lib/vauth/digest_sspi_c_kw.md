# Keywords Index: digest_sspi.c

**Source:** `third_party/curl/lib/vauth/digest_sspi.c`
**Total Keywords:** 389

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Acquire`

```

  /* Acquire our credentials handle */
  status = s_pSecFn->AcquireCredentialsHandle(NULL,
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `AcquireCredentialsHandle`

```
  /* Acquire our credentials handle */
  status = s_pSecFn->AcquireCredentialsHandle(NULL,
                                              (TCHAR *) TEX...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Allocate`

```

  /* Allocate our response buffer */
  output_token = malloc(token_max);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Allow`

```

    /* Allow proper cleanup of the identity structure */
    p_identity = &identity;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `according`

```

  /* Allocate the output buffer according to the max token size as indicated
     by the security package */
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `additional`

```

      /* Pass all additional spaces here */
      while(*chlg && ISBLANK(*chlg))
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `address`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `all`

```
 * data    [in]     - The session handle.
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `allocated`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `already`

```
 *
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `another`

```

  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `any`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `anymore`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `attributes`

```
 * This is used to decode an HTTP DIGEST challenge message into the separate
 * attributes.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `attrs`

```
  SECURITY_STATUS status;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `auth`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `authentication`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)


## B

### `BYTE`

```
  /* Store the challenge for use later */
  digest->input_token = (BYTE *) Curl_memdup(chlg, chlglen + 1);
  if(!digest->input_token)
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `BufferType`

```
  chlg_desc.pBuffers  = &chlg_buf;
  chlg_buf.BufferType = SECBUFFER_TOKEN;
  chlg_buf.pvBuffer   = (void *) Curl_bufref_ptr(chlg);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `bad`

```
  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. *...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `before`

```

  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `being`

```
 * chlg    [in]     - The challenge message.
 * digest  [in/out] - The digest data struct being used and modified.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `blank`

```

  /* If domain is blank or unset, check challenge message for realm */
  if(!identity->Domain || !identity->DomainLength) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `bool`

```
*/
bool Curl_auth_is_digest_supported(void)
{
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `break`

```
      else
        break; /* We are done here */

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `buffer`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `bufref`

```
CURLcode Curl_auth_create_digest_md5_message(struct Curl_easy *data,
                                             const struct bufref *chlg,
         ...
```

[↑ Back to docs](digest_sspi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CURLE_AUTH_ERROR`

```
    failf(data, "SSPI: could not get auth info");
    return CURLE_AUTH_ERROR;
  }
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
    infof(data, "DIGEST-MD5 handshake failure (empty challenge message)");
    return CURLE_BAD_CONTENT_ENCODING;
  }
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
    free(output_token);
    return CURLE_LOGIN_DENIED;
  }
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!output_token)
    return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```

#if defined(USE_WINDOWS_SSPI) && !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CURL_DISABLE_VERBOSE_STRINGS`

```
  else if(status != SEC_E_OK && status != SEC_I_CONTINUE_NEEDED) {
#if !defined(CURL_DISABLE_VERBOSE_STRINGS)
    char buffer[STRERROR_LEN];
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_auth_create_digest_md5_message(struct Curl_easy *data,
                                             const struct bufref *chlg,
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Check`

```

    /* Check for the 'stale' directive */
    for(;;) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CompleteAuthToken`

```
     status == SEC_I_COMPLETE_AND_CONTINUE)
    s_pSecFn->CompleteAuthToken(&credentials, &resp_desc);
  else if(status != SEC_E_OK && status != SEC_I...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Copy`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CredHandle`

```
  unsigned char *output_token = NULL;
  CredHandle credentials;
  CtxtHandle context;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `CtxtHandle`

```
  CredHandle credentials;
  CtxtHandle context;
  PSecPkgInfo SecurityPackage;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_auth_build_spn`

```
  /* Generate our SPN */
  spn = Curl_auth_build_spn(service, data->conn->host.name, NULL);
  if(!spn) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_auth_create_digest_http_message`

```
/*
 * Curl_auth_create_digest_http_message()
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_auth_create_digest_md5_message`

```
/*
 * Curl_auth_create_digest_md5_message()
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_auth_decode_digest_http_message`

```
/*
 * Curl_auth_decode_digest_http_message()
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_auth_digest_cleanup`

```
    if(stale)
      Curl_auth_digest_cleanup(digest);
    else
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_auth_digest_get_pair`

```
      /* Extract a value=content pair */
      if(Curl_auth_digest_get_pair(chlg, value, content, &chlg)) {
        if(strcasecompare(value, "realm"))...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_auth_is_digest_supported`

```
/*
* Curl_auth_is_digest_supported()
*
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_bufref_len`

```
  /* Ensure we have a valid challenge message */
  if(!Curl_bufref_len(chlg)) {
    infof(data, "DIGEST-MD5 handshake failure (empty challenge message...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_bufref_ptr`

```
  chlg_buf.BufferType = SECBUFFER_TOKEN;
  chlg_buf.pvBuffer   = (void *) Curl_bufref_ptr(chlg);
  chlg_buf.cbBuffer   = curlx_uztoul(Curl_bufref_len(...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_bufref_set`

```
  /* Return the response. */
  Curl_bufref_set(out, output_token, resp_buf.cbBuffer, curl_free);

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_create_sspi_identity`

```
    /* Populate our identity structure */
    result = Curl_create_sspi_identity(userp, passwdp, &identity);
    if(result) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_auth_create_digest_md5_message(struct Curl_easy *data,
                                             const struct bufref *chlg,
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_memdup`

```
  /* Store the challenge for use later */
  digest->input_token = (BYTE *) Curl_memdup(chlg, chlglen + 1);
  if(!digest->input_token)
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_override_sspi_http_realm`

```
/*
 * Curl_override_sspi_http_realm()
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_safefree`

```
      s_pSecFn->DeleteSecurityContext(digest->http_context);
      Curl_safefree(digest->http_context);
    }
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_sspi_free_identity`

```
  if(status != SEC_E_OK) {
    Curl_sspi_free_identity(p_identity);
    free(spn);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_sspi_strerror`

```
    infof(data, "schannel: InitializeSecurityContext failed: %s",
          Curl_sspi_strerror(status, buffer, sizeof(buffer)));
#endif
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Curl_timestrcmp`

```
     (passwdp && !digest->passwd) || (!passwdp && digest->passwd) ||
     (userp && digest->user && Curl_timestrcmp(userp, digest->user)) ||
     (pas...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `calloc`

```
    /* Allocate our new context handle */
    digest->http_context = calloc(1, sizeof(CtxtHandle));
    if(!digest->http_context)
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `calls`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `can`

```
      output_token_len = chlg_buf[4].cbBuffer;
    else { /* delete the context so a new one can be made */
      infof(data, "digest_sspi: MakeSignat...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `challenge`

```
 * data    [in]     - The session handle.
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `changed`

```
  /* If the user/passwd that was used to make the identity for http_context
     has changed then delete that context. */
  if((userp && !digest->user...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `char`

```
                                             const struct bufref *chlg,
                                             const char *userp,
              ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `check`

```

  /* If domain is blank or unset, check challenge message for realm */
  if(!identity->Domain || !identity->DomainLength) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `chlg`

```
 * data    [in]     - The session handle.
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `chlg_buf`

```
  SEC_WINNT_AUTH_IDENTITY *p_identity;
  SecBuffer chlg_buf;
  SecBuffer resp_buf;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `chlg_desc`

```
  SecBuffer resp_buf;
  SecBufferDesc chlg_desc;
  SecBufferDesc resp_desc;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `chlglen`

```
{
  size_t chlglen = strlen(chlg);

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `clean`

```

    /* Allow proper cleanup of the identity structure */
    p_identity = &identity;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `cleaned`

```
 *
 * digest    [in/out] - The digest data struct being cleaned up.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `cleanup`

```

    /* Allow proper cleanup of the identity structure */
    p_identity = &identity;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `com`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `comma`

```

      /* Allow the list to be comma-separated */
      if(',' == *chlg)
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `compatibility`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `completion`

```
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *                    holding the result will be stored upon completion.
 ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `conn`

```
  /* Generate our SPN */
  spn = Curl_auth_build_spn(service, data->conn->host.name, NULL);
  if(!spn) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `const`

```
CURLcode Curl_auth_create_digest_md5_message(struct Curl_easy *data,
                                             const struct bufref *chlg,
         ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `content`

```
      char value[DIGEST_MAX_VALUE_LENGTH];
      char content[DIGEST_MAX_CONTENT_LENGTH];

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `context`

```
  CredHandle credentials;
  CtxtHandle context;
  PSecPkgInfo SecurityPackage;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `could`

```
  if(status != SEC_E_OK) {
    failf(data, "SSPI: could not get auth info");
    return CURLE_AUTH_ERROR;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `credentials`

```
  unsigned char *output_token = NULL;
  CredHandle credentials;
  CtxtHandle context;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `curl_free`

```
  /* Return the response. */
  Curl_bufref_set(out, output_token, resp_buf.cbBuffer, curl_free);

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `curl_multibyte`

```
#include "warnless.h"
#include "curl_multibyte.h"
#include "sendf.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `curlx_unicodefree`

```
          if(!dup_domain.tchar_ptr) {
            curlx_unicodefree(domain.tchar_ptr);
            return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `curlx_uztoul`

```
  chlg_buf.pvBuffer   = (void *) Curl_bufref_ptr(chlg);
  chlg_buf.cbBuffer   = curlx_uztoul(Curl_bufref_len(chlg));

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `current`

```
  else
    /* Use the current Windows user */
    p_identity = NULL;
```

[↑ Back to docs](digest_sspi_c_docs.md)


## D

### `DIGEST`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `DIGEST_MAX_CONTENT_LENGTH`

```
      char value[DIGEST_MAX_VALUE_LENGTH];
      char content[DIGEST_MAX_CONTENT_LENGTH];

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `DIGEST_MAX_VALUE_LENGTH`

```
    for(;;) {
      char value[DIGEST_MAX_VALUE_LENGTH];
      char content[DIGEST_MAX_CONTENT_LENGTH];
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Daniel`

```
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Delete`

```
  /* Free our handles */
  s_pSecFn->DeleteSecurityContext(&context);
  s_pSecFn->FreeCredentialsHandle(&credentials);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `DeleteSecurityContext`

```
  /* Free our handles */
  s_pSecFn->DeleteSecurityContext(&context);
  s_pSecFn->FreeCredentialsHandle(&credentials);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Digest`

```

  /* Query the security package for Digest */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_DIGEST),
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `DigestSSP`

```

  /* Query the security package for DigestSSP */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_DIGEST),
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Domain`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's pa...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `DomainLength`

```
  /* If domain is blank or unset, check challenge message for realm */
  if(!identity->Domain || !identity->DomainLength) {
    for(;;) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `daniel`

```
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `data`

```
#include "vauth/digest.h"
#include "urldata.h"
#include "warnless.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `decode`

```
/*
 * Curl_auth_decode_digest_http_message()
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `defined`

```

#if defined(USE_WINDOWS_SSPI) && !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `delete`

```
  /* If the user/passwd that was used to make the identity for http_context
     has changed then delete that context. */
  if((userp && !digest->user...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `digest`

```
#include "vauth/vauth.h"
#include "vauth/digest.h"
#include "urldata.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `digest_sspi`

```
    else { /* delete the context so a new one can be made */
      infof(data, "digest_sspi: MakeSignature failed, error 0x%08lx",
            (long)s...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `digestdata`

```
CURLcode Curl_auth_decode_digest_http_message(const char *chlg,
                                              struct digestdata *digest)
{
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `directive`

```

    /* Check for the 'stale' directive */
    for(;;) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `domain`

```
 *
 * This is used to populate the domain in a SSPI identity structure
 * The realm is extracted from the challenge message and used as the
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `done`

```
      else
        break; /* We are done here */

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `dup_domain`

```
{
  xcharp_u domain, dup_domain;

```

[↑ Back to docs](digest_sspi_c_docs.md)


## E

### `Ensure`

```

  /* Ensure we have a valid challenge message */
  if(!Curl_bufref_len(chlg)) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Extract`

```

      /* Extract a value=content pair */
      if(Curl_auth_digest_get_pair(chlg, value, content, &chlg)) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `else`

```
  }
  else
    /* Use the current Windows user */
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `empty`

```
  if(!Curl_bufref_len(chlg)) {
    infof(data, "DIGEST-MD5 handshake failure (empty challenge message)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `encoded`

```
 *
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `endif`

```
    char buffer[STRERROR_LEN];
#endif

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `error`

```
#include "strcase.h"
#include "strerror.h"

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `evaluate`

```
*
* This is used to evaluate if DIGEST is supported.
*
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `expiry`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `explicitly`

```
 * The realm is extracted from the challenge message and used as the
 * domain if it is not already explicitly set.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `extracted`

```
 * This is used to populate the domain in a SSPI identity structure
 * The realm is extracted from the challenge message and used as the
 * domain if ...
```

[↑ Back to docs](digest_sspi_c_docs.md)


## F

### `FALSE`

```

  return (status == SEC_E_OK ? TRUE : FALSE);
}
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `For`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Free`

```
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
  }
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `FreeContextBuffer`

```
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
  }
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `FreeCredentialsHandle`

```

    s_pSecFn->FreeCredentialsHandle(&credentials);
    Curl_sspi_free_identity(p_identity);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `failed`

```
#if !defined(CURL_DISABLE_VERBOSE_STRINGS)
    infof(data, "schannel: InitializeSecurityContext failed: %s",
          Curl_sspi_strerror(status, buff...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `failf`

```
  if(status != SEC_E_OK) {
    failf(data, "SSPI: could not get auth info");
    return CURLE_AUTH_ERROR;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `failure`

```
  if(!Curl_bufref_len(chlg)) {
    infof(data, "DIGEST-MD5 handshake failure (empty challenge message)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `false`

```
  if(digest->input_token) {
    bool stale = false;
    const char *p = chlg;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `for`

```

  /* Query the security package for Digest */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_DIGEST),
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `format`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's pa...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `free`

```
  if(!spn) {
    free(output_token);
    return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `from`

```
 * This is used to populate the domain in a SSPI identity structure
 * The realm is extracted from the challenge message and used as the
 * domain if ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)


## G

### `Generate`

```

  /* Generate our SPN */
  spn = Curl_auth_build_spn(service, data->conn->host.name, NULL);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `generate`

```
 *
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `generated`

```

  /* Copy the generated response */
  memcpy(resp, output_token, output_token_len);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `get`

```
  if(status != SEC_E_OK) {
    failf(data, "SSPI: could not get auth info");
    return CURLE_AUTH_ERROR;
```

[↑ Back to docs](digest_sspi_c_docs.md)


## H

### `HTTP`

```
 *
 * This is used to decode an HTTP DIGEST challenge message into the separate
 * attributes.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `had`

```

  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `handle`

```
 *
 * data    [in]     - The session handle.
 * chlg    [in]     - The challenge message.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `handles`

```

  /* Free our handles */
  s_pSecFn->DeleteSecurityContext(&context);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `handshake`

```
  if(!Curl_bufref_len(chlg)) {
    infof(data, "DIGEST-MD5 handshake failure (empty challenge message)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `has`

```
  /* If the user/passwd that was used to make the identity for http_context
     has changed then delete that context. */
  if((userp && !digest->user...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `haxx`

```
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `here`

```

      /* Pass all additional spaces here */
      while(*chlg && ISBLANK(*chlg))
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `holding`

```
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *                    holding the result will be stored upon completion.
 ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `host`

```
  /* Generate our SPN */
  spn = Curl_auth_build_spn(service, data->conn->host.name, NULL);
  if(!spn) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `hotmail`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `http_context`

```

  /* If the user/passwd that was used to make the identity for http_context
     has changed then delete that context. */
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)


## I

### `ISBLANK`

```
      /* Pass all additional spaces here */
      while(*chlg && ISBLANK(*chlg))
        chlg++;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `ISC_REQ_USE_HTTP_STYLE`

```
                                                 spn,
                                                 ISC_REQ_USE_HTTP_STYLE, 0, 0,
                 ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `InitializeSecurityContext`

```
  /* Generate our response message */
  status = s_pSecFn->InitializeSecurityContext(&credentials, NULL, spn,
                                        ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `identity`

```
  PSecPkgInfo SecurityPackage;
  SEC_WINNT_AUTH_IDENTITY identity;
  SEC_WINNT_AUTH_IDENTITY *p_identity;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `ignore`

```
        else {
          /* Unknown specifier, ignore it! */
        }
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `imap`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `indicated`

```

  /* Allocate the output buffer according to the max token size as indicated
     by the security package */
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `info`

```
  if(!Curl_bufref_len(chlg)) {
    infof(data, "DIGEST-MD5 handshake failure (empty challenge message)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `infof`

```
  if(!Curl_bufref_len(chlg)) {
    infof(data, "DIGEST-MD5 handshake failure (empty challenge message)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `input`

```

  /* Setup the challenge "input" security buffer */
  chlg_desc.ulVersion = SECBUFFER_VERSION;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `input_token`

```
     provided bad credentials in the previous request or it is stale. */
  if(digest->input_token) {
    bool stale = false;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `input_token_len`

```

  digest->input_token_len = chlglen;

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `into`

```
 *
 * This is used to decode an HTTP DIGEST challenge message into the separate
 * attributes.
```

[↑ Back to docs](digest_sspi_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `later`

```

  /* Store the challenge for use later */
  digest->input_token = (BYTE *) Curl_memdup(chlg, chlglen + 1);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `length`

```

          /* Setup identity's domain and length */
          domain.tchar_ptr = curlx_convert_UTF8_to_tchar((char *) content);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `list`

```

      /* Allow the list to be comma-separated */
      if(',' == *chlg)
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `long`

```
  SECURITY_STATUS status;
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */
```

[↑ Back to docs](digest_sspi_c_docs.md)


## M

### `MD5`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `MakeSignature`

```

    status = s_pSecFn->MakeSignature(digest->http_context, 0, &chlg_desc, 0);
    if(status == SEC_E_OK)
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `made`

```
      output_token_len = chlg_buf[4].cbBuffer;
    else { /* delete the context so a new one can be made */
      infof(data, "digest_sspi: MakeSignat...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `make`

```

  /* If the user/passwd that was used to make the identity for http_context
     has changed then delete that context. */
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `malloc`

```
  /* Allocate our response buffer */
  output_token = malloc(token_max);
  if(!output_token)
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `max`

```
  TCHAR *spn = NULL;
  size_t token_max = 0;
  unsigned char *output_token = NULL;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `means`

```

  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `memcpy`

```
  /* Copy the generated response */
  memcpy(resp, output_token, output_token_len);
  resp[output_token_len] = 0;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `message`

```
/*
 * Curl_auth_create_digest_md5_message()
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `modified`

```
 * chlg    [in]     - The challenge message.
 * digest  [in/out] - The digest data struct being used and modified.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_sspi_c_docs.md)


## N

### `NULL`

```
  CURLcode result = CURLE_OK;
  TCHAR *spn = NULL;
  size_t token_max = 0;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `None`

```
*
* Parameters: None
*
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `name`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's pa...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `new`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `newly`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `not`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `now`

```
        else {
          /* Unknown specifier, ignore it! */
        }
```

[↑ Back to docs](digest_sspi_c_docs.md)


## O

### `one`

```
*
* Parameters: None
*
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `our`

```

  /* Allocate our response buffer */
  output_token = malloc(token_max);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `out`

```
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `outlen`

```
 *                    holding the result will be stored upon completion.
 * outlen  [out]    - The length of the output message.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `outptr`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `output`

```
  size_t token_max = 0;
  unsigned char *output_token = NULL;
  CredHandle credentials;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `output_token`

```
  size_t token_max = 0;
  unsigned char *output_token = NULL;
  CredHandle credentials;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `output_token_len`

```
  BYTE *output_token;
  size_t output_token_len = 0;
  PSecPkgInfo SecurityPackage;
```

[↑ Back to docs](digest_sspi_c_docs.md)


## P

### `PSecPkgInfo`

```
{
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Parameters`

```
*
* Parameters: None
*
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Pass`

```

      /* Pass all additional spaces here */
      while(*chlg && ISBLANK(*chlg))
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Populate`

```
  if(userp && *userp) {
    /* Populate our identity structure */
    result = Curl_create_sspi_identity(userp, passwdp, &identity);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `p_identity`

```
  SEC_WINNT_AUTH_IDENTITY identity;
  SEC_WINNT_AUTH_IDENTITY *p_identity;
  SecBuffer chlg_buf;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `package`

```

  /* Query the security package for Digest */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_DIGEST),
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `pair`

```

      /* Extract a value=content pair */
      if(Curl_auth_digest_get_pair(chlg, value, content, &chlg)) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `passwd`

```
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's password.
 * service [in]     - The service typ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `passwdp`

```
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's password.
 * service [in]     - The service typ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `password`

```
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's password.
 * service [in]     - The service typ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `path`

```
 * request [in]     - The HTTP request.
 * uripath [in]     - The path of the HTTP uri.
 * digest  [in/out] - The digest data struct being used and mo...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `pointer`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `pop`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `populate`

```
 *
 * This is used to populate the domain in a SSPI identity structure
 * The realm is extracted from the challenge message and used as the
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `present`

```

    /* Setup the challenge "input" security buffer if present */
    chlg_desc.ulVersion    = SECBUFFER_VERSION;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `previous`

```
  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. *...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `proper`

```

    /* Allow proper cleanup of the identity structure */
    p_identity = &identity;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `provided`

```
  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. *...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_sspi_c_docs.md)


## Q

### `Query`

```

  /* Query the security package for Digest */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_DIGEST),
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `QuerySecurityPackageInfo`

```
  /* Query the security package for Digest */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_DIGEST),
                          ...
```

[↑ Back to docs](digest_sspi_c_docs.md)


## R

### `RFC2831`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Release`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Reset`

```

  /* Reset any variables */
  digest->input_token_len = 0;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Return`

```
*
* Returns TRUE if DIGEST is supported by Windows SSPI.
*/
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Returns`

```
*
* Returns TRUE if DIGEST is supported by Windows SSPI.
*/
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `ready`

```
 *
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `realm`

```
/*
 * Curl_override_sspi_http_realm()
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `recipient`

```
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `request`

```
  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. *...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `required`

```

  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `resp`

```
 *
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `resp_buf`

```
  SecBuffer chlg_buf;
  SecBuffer resp_buf;
  SecBufferDesc chlg_desc;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `resp_desc`

```
  SecBufferDesc chlg_desc;
  SecBufferDesc resp_desc;
  SECURITY_STATUS status;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `response`

```
 *
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `result`

```
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `return`

```

  return (status == SEC_E_OK ? TRUE : FALSE);
}
```

[↑ Back to docs](digest_sspi_c_docs.md)


## S

### `SECBUFFER_PADDING`

```
    chlg_buf[3].cbBuffer   = 0;
    chlg_buf[4].BufferType = SECBUFFER_PADDING;
    chlg_buf[4].pvBuffer   = output_token;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SECBUFFER_PKG_PARAMS`

```
    chlg_buf[0].cbBuffer   = 0;
    chlg_buf[1].BufferType = SECBUFFER_PKG_PARAMS;
    chlg_buf[1].pvBuffer   = (void *) request;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SECBUFFER_TOKEN`

```
  chlg_desc.pBuffers  = &chlg_buf;
  chlg_buf.BufferType = SECBUFFER_TOKEN;
  chlg_buf.pvBuffer   = (void *) Curl_bufref_ptr(chlg);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SECBUFFER_VERSION`

```
  /* Setup the challenge "input" security buffer */
  chlg_desc.ulVersion = SECBUFFER_VERSION;
  chlg_desc.cBuffers  = 1;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SECPKG_CRED_OUTBOUND`

```
                                              (TCHAR *) TEXT(SP_NAME_DIGEST),
                                              SECPKG_CRED_OUTBOUND, NULL...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SECURITY_STATUS`

```
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SEC_E_INSUFFICIENT_MEMORY`

```

    if(status == SEC_E_INSUFFICIENT_MEMORY)
      return CURLE_OUT_OF_MEMORY;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SEC_E_OK`

```
  /* Release the package buffer as it is not required anymore */
  if(status == SEC_E_OK) {
    s_pSecFn->FreeContextBuffer(SecurityPackage);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SEC_I_COMPLETE_AND_CONTINUE`

```
  if(status == SEC_I_COMPLETE_NEEDED ||
     status == SEC_I_COMPLETE_AND_CONTINUE)
    s_pSecFn->CompleteAuthToken(&credentials, &resp_desc);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SEC_I_COMPLETE_NEEDED`

```

  if(status == SEC_I_COMPLETE_NEEDED ||
     status == SEC_I_COMPLETE_AND_CONTINUE)
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SEC_I_CONTINUE_NEEDED`

```
    s_pSecFn->CompleteAuthToken(&credentials, &resp_desc);
  else if(status != SEC_E_OK && status != SEC_I_CONTINUE_NEEDED) {
#if !defined(CURL_DISABL...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SEC_WINNT_AUTH_IDENTITY`

```
  PSecPkgInfo SecurityPackage;
  SEC_WINNT_AUTH_IDENTITY identity;
  SEC_WINNT_AUTH_IDENTITY *p_identity;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SPN`

```

  /* Generate our SPN */
  spn = Curl_auth_build_spn(service, data->conn->host.name, NULL);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SP_NAME_DIGEST`

```
  /* Query the security package for Digest */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_DIGEST),
                          ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SSPI`

```

#if defined(USE_WINDOWS_SSPI) && !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `STRERROR_LEN`

```
#if !defined(CURL_DISABLE_VERBOSE_STRINGS)
    char buffer[STRERROR_LEN];
#endif
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SecBuffer`

```
  SEC_WINNT_AUTH_IDENTITY *p_identity;
  SecBuffer chlg_buf;
  SecBuffer resp_buf;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SecBufferDesc`

```
  SecBuffer resp_buf;
  SecBufferDesc chlg_desc;
  SecBufferDesc resp_desc;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `SecurityPackage`

```
{
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Setup`

```

  /* Setup the challenge "input" security buffer */
  chlg_desc.ulVersion = SECBUFFER_VERSION;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Stenberg`

```
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Steve`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Store`

```

  /* Store the challenge for use later */
  digest->input_token = (BYTE *) Curl_memdup(chlg, chlglen + 1);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `schannel`

```
#if !defined(CURL_DISABLE_VERBOSE_STRINGS)
    infof(data, "schannel: InitializeSecurityContext failed: %s",
          Curl_sspi_strerror(status, buff...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `security`

```

  /* Query the security package for Digest */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_DIGEST),
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `sendf`

```
#include "curl_multibyte.h"
#include "sendf.h"
#include "strdup.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `sending`

```
 * This is used to generate an already encoded DIGEST-MD5 response message
 * ready for sending to the recipient.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `separate`

```

      /* Allow the list to be comma-separated */
      if(',' == *chlg)
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `separated`

```

      /* Allow the list to be comma-separated */
      if(',' == *chlg)
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `service`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `session`

```
 *
 * data    [in]     - The session handle.
 * chlg    [in]     - The challenge message.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `size`

```
  TCHAR *spn = NULL;
  size_t token_max = 0;
  unsigned char *output_token = NULL;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `size_t`

```
  TCHAR *spn = NULL;
  size_t token_max = 0;
  unsigned char *output_token = NULL;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `sizeof`

```
    infof(data, "schannel: InitializeSecurityContext failed: %s",
          Curl_sspi_strerror(status, buffer, sizeof(buffer)));
#endif
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `smtp`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `spaces`

```

      /* Pass all additional spaces here */
      while(*chlg && ISBLANK(*chlg))
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `specific`

```
 *
 * This is used to clean up the digest specific data.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `specifier`

```
        else {
          /* Unknown specifier, ignore it! */
        }
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `spn`

```
  CURLcode result = CURLE_OK;
  TCHAR *spn = NULL;
  size_t token_max = 0;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `stale`

```
  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. *...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `status`

```
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `steve_holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `storage`

```
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result storage.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `stored`

```
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *                    holding the result will be stored upon completion.
 ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `strcase`

```
#include "strdup.h"
#include "strcase.h"
#include "strerror.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `strcasecompare`

```
      if(Curl_auth_digest_get_pair(chlg, value, content, &chlg)) {
        if(strcasecompare(value, "realm")) {

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `strdup`

```
#include "sendf.h"
#include "strdup.h"
#include "strcase.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `strerror`

```
#include "strcase.h"
#include "strerror.h"

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `strlen`

```
{
  size_t chlglen = strlen(chlg);

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `struct`

```
 */
CURLcode Curl_auth_create_digest_md5_message(struct Curl_easy *data,
                                             const struct bufref *chlg,
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `structure`

```
  if(userp && *userp) {
    /* Populate our identity structure */
    result = Curl_create_sspi_identity(userp, passwdp, &identity);
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `such`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `supported`

```
/*
* Curl_auth_is_digest_supported()
*
```

[↑ Back to docs](digest_sspi_c_docs.md)


## T

### `TCHAR`

```
  /* Query the security package for Digest */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_DIGEST),
                          ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `TEXT`

```
  /* Query the security package for Digest */
  status = s_pSecFn->QuerySecurityPackageInfo((TCHAR *) TEXT(SP_NAME_DIGEST),
                          ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `TRUE`

```
*
* Returns TRUE if DIGEST is supported by Windows SSPI.
*/
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `TimeStamp`

```
  unsigned long attrs;
  TimeStamp expiry; /* For Windows 9x compatibility of SSPI calls */

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `tbyte_ptr`

```
          free(identity->Domain);
          identity->Domain = dup_domain.tbyte_ptr;
          identity->DomainLength = curlx_uztoul(_tcslen(dup_domai...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `tchar_ptr`

```
          /* Setup identity's domain and length */
          domain.tchar_ptr = curlx_convert_UTF8_to_tchar((char *) content);
          if(!domain.tc...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `that`

```

  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `then`

```
 *
 * RFC2831 DIGEST-MD5 authentication
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `there`

```

  /* We had an input token before so if there is another one now that means we
     provided bad credentials in the previous request or it is stale. ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `token`

```
  TCHAR *spn = NULL;
  size_t token_max = 0;
  unsigned char *output_token = NULL;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `token_max`

```
  TCHAR *spn = NULL;
  size_t token_max = 0;
  unsigned char *output_token = NULL;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `true`

```
      if(strcasecompare(value, "stale") &&
         strcasecompare(content, "true")) {
        stale = true;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `type`

```
 * passwdp [in]     - The user's password.
 * service [in]     - The service type such as http, smtp, pop or imap.
 * out     [out]    - The result st...
```

[↑ Back to docs](digest_sspi_c_docs.md)


## U

### `USE_WINDOWS_SSPI`

```

#if defined(USE_WINDOWS_SSPI) && !defined(CURL_DISABLE_DIGEST_AUTH)

```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Unknown`

```
        else {
          /* Unknown specifier, ignore it! */
        }
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Use`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's pa...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `User`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's pa...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `unset`

```

  /* If domain is blank or unset, check challenge message for realm */
  if(!identity->Domain || !identity->DomainLength) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `unsigned`

```
  size_t token_max = 0;
  unsigned char *output_token = NULL;
  CredHandle credentials;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `upon`

```
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *                    holding the result will be stored upon completion.
 ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `uri`

```
{
  PSecPkgInfo SecurityPackage;
  SECURITY_STATUS status;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `uripath`

```
 * request [in]     - The HTTP request.
 * uripath [in]     - The path of the HTTP uri.
 * digest  [in/out] - The digest data struct being used and mo...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `urldata`

```
#include "vauth/digest.h"
#include "urldata.h"
#include "warnless.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `used`

```
*
* This is used to evaluate if DIGEST is supported.
*
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `user`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's pa...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `username`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's pa...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `userp`

```
 * chlg    [in]     - The challenge message.
 * userp   [in]     - The username in the format User or Domain\User.
 * passwdp [in]     - The user's pa...
```

[↑ Back to docs](digest_sspi_c_docs.md)


## V

### `valid`

```

  /* Ensure we have a valid challenge message */
  if(!Curl_bufref_len(chlg)) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `value`

```
    for(;;) {
      char value[DIGEST_MAX_VALUE_LENGTH];
      char content[DIGEST_MAX_CONTENT_LENGTH];
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `variables`

```

  /* Reset any variables */
  digest->input_token_len = 0;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `vauth`

```

#include "vauth/vauth.h"
#include "vauth/digest.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `void`

```
*/
bool Curl_auth_is_digest_supported(void)
{
```

[↑ Back to docs](digest_sspi_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `Windows`

```
*
* Returns TRUE if DIGEST is supported by Windows SSPI.
*/
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `warnless`

```
#include "urldata.h"
#include "warnless.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `was`

```

  /* If the user/passwd that was used to make the identity for http_context
     has changed then delete that context. */
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `where`

```
 * digest  [in/out] - The digest data struct being used and modified.
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *  ...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `while`

```
      /* Pass all additional spaces here */
      while(*chlg && ISBLANK(*chlg))
        chlg++;
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `will`

```
 * outptr  [in/out] - The address where a pointer to newly allocated memory
 *                    holding the result will be stored upon completion.
 ...
```

[↑ Back to docs](digest_sspi_c_docs.md)


## X

### `xcharp_u`

```
{
  xcharp_u domain, dup_domain;

```

[↑ Back to docs](digest_sspi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](digest_sspi_c_docs.md)


## _

### `_tcsdup`

```

          dup_domain.tchar_ptr = _tcsdup(domain.tchar_ptr);
          if(!dup_domain.tchar_ptr) {
```

[↑ Back to docs](digest_sspi_c_docs.md)

### `_tcslen`

```
          identity->Domain = dup_domain.tbyte_ptr;
          identity->DomainLength = curlx_uztoul(_tcslen(dup_domain.tchar_ptr));
          dup_domai...
```

[↑ Back to docs](digest_sspi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
