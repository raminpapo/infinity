# Keywords Index: spnego_gssapi.c

**Source:** `third_party/curl/lib/vauth/spnego_gssapi.c`
**Total Keywords:** 264

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `API`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `address`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `again`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `allocated`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `already`

```
 *
 * This is used to decode an already encoded SPNEGO (Negotiate) challenge
 * message.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `any`

```
     * rejected it (since we are again here). Exit with an error since we
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `anymore`

```

  /* Free the decoded challenge as it is not required anymore */
  Curl_safefree(input_token.value);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `anything`

```
     * rejected it (since we are again here). Exit with an error since we
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `authentication`

```
  if(nego->context && nego->status == GSS_S_COMPLETE) {
    /* We finished successfully our part of authentication, but server
     * rejected it (sin...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## B

### `Base64`

```

  /* Base64 encode the already generated response */
  result = Curl_base64_encode(nego->output_token.value,
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `base`

```
#include "urldata.h"
#include "curl_base64.h"
#include "curl_gssapi.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `base64`

```
#include "urldata.h"
#include "curl_base64.h"
#include "curl_gssapi.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `being`

```
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotiate data struct being used and modified.
...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `better`

```
     * rejected it (since we are again here). Exit with an error since we
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `bool`

```
 */
bool Curl_auth_is_spnego_supported(void)
{
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `buffer`

```
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `but`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `CURLE_AUTH_ERROR`

```

      return CURLE_AUTH_ERROR;
    }
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
      infof(data, "SPNEGO handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
    }
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `CURLE_LOGIN_DENIED`

```
    Curl_auth_cleanup_spnego(nego);
    return CURLE_LOGIN_DENIED;
  }
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!spn)
      return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `CURLE_REMOTE_ACCESS_DENIED`

```

    return CURLE_REMOTE_ACCESS_DENIED;
  }
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_auth_decode_spnego_message(struct Curl_easy *data,
                                         const char *user,
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_auth_build_spn`

```
    /* Generate our SPN */
    char *spn = Curl_auth_build_spn(service, NULL, host);
    if(!spn)
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_auth_cleanup_spnego`

```
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
    return CURLE_LOGIN_DENIED;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_auth_create_spnego_message`

```
/*
 * Curl_auth_create_spnego_message()
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_auth_decode_spnego_message`

```
/*
 * Curl_auth_decode_spnego_message()
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_auth_is_spnego_supported`

```
/*
 * Curl_auth_is_spnego_supported()
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_base64_decode`

```
    if(*chlg64 != '=') {
      result = Curl_base64_decode(chlg64, &chlg, &chlglen);
      if(result)
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_base64_encode`

```
  /* Base64 encode the already generated response */
  result = Curl_base64_encode(nego->output_token.value,
                              nego->outpu...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_auth_decode_spnego_message(struct Curl_easy *data,
                                         const char *user,
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_gss_init_sec_context`

```
  /* Generate our challenge-response message */
  major_status = Curl_gss_init_sec_context(data,
                                           &minor_sta...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_gss_log_error`

```
    if(GSS_ERROR(major_status)) {
      Curl_gss_log_error(data, "gss_import_name() failed: ",
                         major_status, minor_status);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_safefree`

```
  /* Free the decoded challenge as it is not required anymore */
  Curl_safefree(input_token.value);

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Curl_spnego_mech_oid`

```
                                           nego->spn,
                                           &Curl_spnego_mech_oid,
                              ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `cannot`

```
     * rejected it (since we are again here). Exit with an error since we
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `challenge`

```
 *
 * This is used to decode an already encoded SPNEGO (Negotiate) challenge
 * message.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `char`

```
CURLcode Curl_auth_decode_spnego_message(struct Curl_easy *data,
                                         const char *user,
                          ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `chlg`

```
 * host        [in]     - The hostname.
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotia...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `chlg64`

```
 * host        [in]     - The hostname.
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotia...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `chlglen`

```
  CURLcode result = CURLE_OK;
  size_t chlglen = 0;
  unsigned char *chlg = NULL;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `clean`

```
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
    return CURLE_LOGIN_DENIED;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `cleaned`

```
 *
 * nego     [in/out] - The Negotiate data struct being cleaned up.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `completion`

```
 * outptr      [in/out] - The address where a pointer to newly allocated memory
 *                        holding the result will be stored upon compl...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `const`

```
CURLcode Curl_auth_decode_spnego_message(struct Curl_easy *data,
                                         const char *user,
                          ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `context`

```

  if(nego->context && nego->status == GSS_S_COMPLETE) {
    /* We finished successfully our part of authentication, but server
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `curl_base64`

```
#include "urldata.h"
#include "curl_base64.h"
#include "curl_gssapi.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `curl_gssapi`

```
#include "curl_base64.h"
#include "curl_gssapi.h"
#include "warnless.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `curl_multibyte`

```
#include "warnless.h"
#include "curl_multibyte.h"
#include "sendf.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Decode`

```
  if(chlg64 && *chlg64) {
    /* Decode the base-64 encoded challenge message */
    if(*chlg64 != '=') {
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Domain`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `data`

```
#include "vauth/vauth.h"
#include "urldata.h"
#include "curl_base64.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `decode`

```
/*
 * Curl_auth_decode_spnego_message()
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `decoded`

```

  /* Free the decoded challenge as it is not required anymore */
  Curl_safefree(input_token.value);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `defined`

```

#if defined(HAVE_GSSAPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## E

### `Ensure`

```

    /* Ensure we have a valid challenge message */
    if(!chlg) {
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Exit`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `empty`

```
    if(!chlg) {
      infof(data, "SPNEGO handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `encode`

```
 *
 * This is used to decode an already encoded SPNEGO (Negotiate) challenge
 * message.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `encoded`

```
 *
 * This is used to decode an already encoded SPNEGO (Negotiate) challenge
 * message.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `endif`

```

#endif /* HAVE_GSSAPI && USE_SPNEGO */

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `error`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `evaluate`

```
 *
 * This is used to evaluate if SPNEGO (Negotiate) is supported.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## F

### `FALSE`

```
  nego->status = 0;
  nego->noauthpersist = FALSE;
  nego->havenoauthpersist = FALSE;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Free`

```

  /* Free the decoded challenge as it is not required anymore */
  Curl_safefree(input_token.value);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `failed`

```
    if(GSS_ERROR(major_status)) {
      Curl_gss_log_error(data, "gss_import_name() failed: ",
                         major_status, minor_status);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `failure`

```
    if(!chlg) {
      infof(data, "SPNEGO handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `finished`

```
  if(nego->context && nego->status == GSS_S_COMPLETE) {
    /* We finished successfully our part of authentication, but server
     * rejected it (sin...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `for`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `format`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `free`

```

      free(spn);

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## G

### `GSS`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `GSS_C_EMPTY_BUFFER`

```
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `GSS_C_NO_BUFFER`

```
  if(nego->context != GSS_C_NO_CONTEXT) {
    gss_delete_sec_context(&minor_status, &nego->context, GSS_C_NO_BUFFER);
    nego->context = GSS_C_NO_CON...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `GSS_C_NO_CHANNEL_BINDINGS`

```
                                           &Curl_spnego_mech_oid,
                                           GSS_C_NO_CHANNEL_BINDINGS,
              ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `GSS_C_NO_CONTEXT`

```
  /* Free our security context */
  if(nego->context != GSS_C_NO_CONTEXT) {
    gss_delete_sec_context(&minor_status, &nego->context, GSS_C_NO_BUFFER)...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `GSS_C_NO_NAME`

```
  /* Free the SPN */
  if(nego->spn != GSS_C_NO_NAME) {
    gss_release_name(&minor_status, &nego->spn);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `GSS_C_NT_HOSTBASED_SERVICE`

```
    major_status = gss_import_name(&minor_status, &spn_token,
                                   GSS_C_NT_HOSTBASED_SERVICE,
                         ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `GSS_ERROR`

```
                                   &nego->spn);
    if(GSS_ERROR(major_status)) {
      Curl_gss_log_error(data, "gss_import_name() failed: ",
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `GSS_S_COMPLETE`

```

  if(nego->context && nego->status == GSS_S_COMPLETE) {
    /* We finished successfully our part of authentication, but server
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Generate`

```
  if(!nego->spn) {
    /* Generate our SPN */
    char *spn = Curl_auth_build_spn(service, NULL, host);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `generate`

```
 *
 * This is used to generate an already encoded SPNEGO (Negotiate) response
 * message ready for sending to the recipient.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `generated`

```

  /* Base64 encode the already generated response */
  result = Curl_base64_encode(nego->output_token.value,
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `gss_buffer_desc`

```
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `gss_delete_sec_context`

```
  if(nego->context != GSS_C_NO_CONTEXT) {
    gss_delete_sec_context(&minor_status, &nego->context, GSS_C_NO_BUFFER);
    nego->context = GSS_C_NO_CON...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `gss_import_name`

```
    /* Import the SPN */
    major_status = gss_import_name(&minor_status, &spn_token,
                                   GSS_C_NT_HOSTBASED_SERVICE,
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `gss_init_sec_context`

```
  /* Generate our challenge-response message */
  major_status = Curl_gss_init_sec_context(data,
                                           &minor_sta...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `gss_release_buffer`

```
    if(output_token.value)
      gss_release_buffer(&unused_status, &output_token);

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `gss_release_name`

```
  if(nego->spn != GSS_C_NO_NAME) {
    gss_release_name(&minor_status, &nego->spn);
    nego->spn = GSS_C_NO_NAME;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## H

### `HAVE_GSSAPI`

```

#if defined(HAVE_GSSAPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `handle`

```
 *
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `handshake`

```
    if(!chlg) {
      infof(data, "SPNEGO handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `havemultiplerequests`

```
  nego->havenegdata = FALSE;
  nego->havemultiplerequests = FALSE;
}
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `havenegdata`

```
  nego->havenoauthpersist = FALSE;
  nego->havenegdata = FALSE;
  nego->havemultiplerequests = FALSE;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `havenoauthpersist`

```
  nego->noauthpersist = FALSE;
  nego->havenoauthpersist = FALSE;
  nego->havenegdata = FALSE;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `here`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `holding`

```
 * outptr      [in/out] - The address where a pointer to newly allocated memory
 *                        holding the result will be stored upon compl...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `host`

```
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - The hostname.
 * chlg64      [in]     - The opti...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `hostname`

```
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - The hostname.
 * chlg64      [in]     - The opti...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Import`

```

    /* Import the SPN */
    major_status = gss_import_name(&minor_status, &spn_token,
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `imap`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `infof`

```
    if(!chlg) {
      infof(data, "SPNEGO handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `input`

```
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc output_token = GSS_C_EMPTY_BUF...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `input_token`

```
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc output_token = GSS_C_EMPTY_BUF...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `invent`

```
     * rejected it (since we are again here). Exit with an error since we
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `length`

```
    spn_token.value = spn;
    spn_token.length = strlen(spn);

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `library`

```
 *
 * Returns TRUE if Negotiate supported by the GSS-API library.
 */
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## M

### `Mechanism`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `major_status`

```
  unsigned char *chlg = NULL;
  OM_uint32 major_status;
  OM_uint32 minor_status;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `message`

```
/*
 * Curl_auth_decode_spnego_message()
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `minor_status`

```
  OM_uint32 major_status;
  OM_uint32 minor_status;
  OM_uint32 unused_status;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `modified`

```
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotiate data struct being used and modified.
...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## N

### `NULL`

```
  size_t chlglen = 0;
  unsigned char *chlg = NULL;
  OM_uint32 major_status;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Negotiate`

```
 *
 * This is used to evaluate if SPNEGO (Negotiate) is supported.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Negotiation`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `None`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `nego`

```
/*
 * Curl_auth_is_spnego_supported()
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `negotiatedata`

```
                                         const char *chlg64,
                                         struct negotiatedata *nego)
{
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `newly`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `noauthpersist`

```
  nego->status = 0;
  nego->noauthpersist = FALSE;
  nego->havenoauthpersist = FALSE;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `not`

```
     * rejected it (since we are again here). Exit with an error since we
     * cannot invent anything better */
    Curl_auth_cleanup_spnego(nego);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## O

### `OM_uint32`

```
  unsigned char *chlg = NULL;
  OM_uint32 major_status;
  OM_uint32 minor_status;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `optional`

```
 * host        [in]     - The hostname.
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotia...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `our`

```
  if(nego->context && nego->status == GSS_S_COMPLETE) {
    /* We finished successfully our part of authentication, but server
     * rejected it (sin...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `out`

```
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotiate data struct being used and modified.
...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `outlen`

```
 *                        holding the result will be stored upon completion.
 * outlen      [out]    - The length of the output message.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `outptr`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `output`

```
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc output_token = GSS_C_EMPTY_BUFFER;

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `output_token`

```
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc output_token = GSS_C_EMPTY_BUFFER;

```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## P

### `Parameters`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Populate`

```

    /* Populate the SPN structure */
    spn_token.value = spn;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Protected`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `passwdp`

```
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The user's password.
 * service     [in]     - The...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `password`

```
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The user's password.
 * service     [in]     - The...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `pointer`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `pop`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `previous`

```

  /* Free previous token */
  if(nego->output_token.length && nego->output_token.value)
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## R

### `RFC4178`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Reset`

```

  /* Reset any variables */
  nego->status = 0;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Returns`

```
 *
 * Returns TRUE if Negotiate supported by the GSS-API library.
 */
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `ready`

```
 *
 * This is used to decode an already encoded SPNEGO (Negotiate) challenge
 * message.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `recipient`

```
 * This is used to generate an already encoded SPNEGO (Negotiate) response
 * message ready for sending to the recipient.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `rejected`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `required`

```

  /* Free the decoded challenge as it is not required anymore */
  Curl_safefree(input_token.value);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `response`

```

  /* Generate our challenge-response message */
  major_status = Curl_gss_init_sec_context(data,
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `result`

```
{
  CURLcode result = CURLE_OK;
  size_t chlglen = 0;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `return`

```
{
  return TRUE;
}
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `SPN`

```

#if defined(HAVE_GSSAPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `SPNEGO`

```

#if defined(HAVE_GSSAPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Setup`

```

    /* Setup the challenge "input" security buffer */
    input_token.value = chlg;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Simple`

```
 *
 * RFC4178 Simple and Protected GSS-API Negotiation Mechanism
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `security`

```

    /* Setup the challenge "input" security buffer */
    input_token.value = chlg;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `sendf`

```
#include "curl_multibyte.h"
#include "sendf.h"

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `sending`

```
 * This is used to generate an already encoded SPNEGO (Negotiate) response
 * message ready for sending to the recipient.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `server`

```
  if(nego->context && nego->status == GSS_S_COMPLETE) {
    /* We finished successfully our part of authentication, but server
     * rejected it (sin...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `service`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `session`

```
 *
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `since`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `size_t`

```
  CURLcode result = CURLE_OK;
  size_t chlglen = 0;
  unsigned char *chlg = NULL;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `smtp`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `specific`

```
 *
 * This is used to clean up the SPNEGO (Negotiate) specific data.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `spn`

```
/*
 * Curl_auth_is_spnego_supported()
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `spn_token`

```
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `status`

```
  unsigned char *chlg = NULL;
  OM_uint32 major_status;
  OM_uint32 minor_status;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `stored`

```
 * outptr      [in/out] - The address where a pointer to newly allocated memory
 *                        holding the result will be stored upon compl...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `strlen`

```
    spn_token.value = spn;
    spn_token.length = strlen(spn);

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `struct`

```
 * chlg64      [in]     - The optional base64 encoded challenge message.
 * nego        [in/out] - The Negotiate data struct being used and modified.
...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `structure`

```

    /* Populate the SPN structure */
    spn_token.value = spn;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `successfully`

```
  if(nego->context && nego->status == GSS_S_COMPLETE) {
    /* We finished successfully our part of authentication, but server
     * rejected it (sin...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `such`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `supported`

```
/*
 * Curl_auth_is_spnego_supported()
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## T

### `TRUE`

```
 *
 * Returns TRUE if Negotiate supported by the GSS-API library.
 */
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `token`

```
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `type`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in]     - T...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## U

### `USE_SPNEGO`

```

#if defined(HAVE_GSSAPI) && defined(USE_SPNEGO)

```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `User`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `unsigned`

```
  size_t chlglen = 0;
  unsigned char *chlg = NULL;
  OM_uint32 major_status;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `unused_status`

```
  OM_uint32 minor_status;
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `upon`

```
 * outptr      [in/out] - The address where a pointer to newly allocated memory
 *                        holding the result will be stored upon compl...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `urldata`

```
#include "vauth/vauth.h"
#include "urldata.h"
#include "curl_base64.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `used`

```
 *
 * This is used to evaluate if SPNEGO (Negotiate) is supported.
 *
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `user`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `username`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `userp`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username in the format User or Domain\User.
 * passwdp     [in]     - The ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## V

### `valid`

```

    /* Ensure we have a valid challenge message */
    if(!chlg) {
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `value`

```
    /* Populate the SPN structure */
    spn_token.value = spn;
    spn_token.length = strlen(spn);
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `variables`

```

  /* Reset any variables */
  nego->status = 0;
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `vauth`

```

#include "vauth/vauth.h"
#include "urldata.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `void`

```
 */
bool Curl_auth_is_spnego_supported(void)
{
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `warnless`

```
#include "curl_gssapi.h"
#include "warnless.h"
#include "curl_multibyte.h"
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `where`

```
 * nego        [in/out] - The Negotiate data struct being used and modified.
 * outptr      [in/out] - The address where a pointer to newly allocated ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `will`

```
 * outptr      [in/out] - The address where a pointer to newly allocated memory
 *                        holding the result will be stored upon compl...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `with`

```
    /* We finished successfully our part of authentication, but server
     * rejected it (since we are again here). Exit with an error since we
     ...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](spnego_gssapi_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](spnego_gssapi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
