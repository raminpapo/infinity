# Keywords Index: krb5_gssapi.c

**Source:** `third_party/curl/lib/vauth/krb5_gssapi.c`
**Total Keywords:** 275

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `API`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Allocate`

```

  /* Allocate our message */
  messagelen = 4;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `already`

```
 *
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `anymore`

```

  /* Free the challenge as it is not required anymore */
  gss_release_buffer(&unused_status, &output_token);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `append`

```

  /* If given, append the authorization identity. */

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `authentication`

```
 * host        [in[     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `authorization`

```
 * data    [in]     - The session handle.
 * authzid [in]     - The authorization identity if some.
 * chlg    [in]     - Optional challenge message.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `authzid`

```
 * data    [in]     - The session handle.
 * authzid [in]     - The authorization identity if some.
 * chlg    [in]     - Optional challenge message.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## B

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `being`

```
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [ou...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `bool`

```
 */
bool Curl_auth_is_gssapi_supported(void)
{
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `buffer`

```
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `bufref`

```
                                              const bool mutual_auth,
                                              const struct bufref *chlg,
       ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `CURLE_AUTH_ERROR`

```

      return CURLE_AUTH_ERROR;
    }
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `CURLE_BAD_CONTENT_ENCODING`

```
      infof(data, "GSSAPI handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
    }
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `CURLE_OK`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
    if(!spn)
      return CURLE_OUT_OF_MEMORY;

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `CURLcode`

```
 */
CURLcode Curl_auth_create_gssapi_user_message(struct Curl_easy *data,
                                              const char *userp,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_auth_build_spn`

```
    /* Generate our SPN */
    char *spn = Curl_auth_build_spn(service, NULL, host);
    if(!spn)
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_auth_cleanup_gssapi`

```
/*
 * Curl_auth_cleanup_gssapi()
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_auth_create_gssapi_security_message`

```
/*
 * Curl_auth_create_gssapi_security_message()
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_auth_create_gssapi_user_message`

```
/*
 * Curl_auth_create_gssapi_user_message()
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_auth_is_gssapi_supported`

```
/*
 * Curl_auth_is_gssapi_supported()
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_bufref_len`

```
  if(chlg) {
    if(!Curl_bufref_len(chlg)) {
      infof(data, "GSSAPI handshake failure (empty challenge message)");
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_bufref_memdup`

```
  if(output_token.value && output_token.length) {
    result = Curl_bufref_memdup(out, output_token.value, output_token.length);
    gss_release_buffe...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_bufref_ptr`

```
    }
    input_token.value = (void *) Curl_bufref_ptr(chlg);
    input_token.length = Curl_bufref_len(chlg);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_bufref_set`

```
  else
    Curl_bufref_set(out, mutual_auth? "": NULL, 0, NULL);

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_easy`

```
 */
CURLcode Curl_auth_create_gssapi_user_message(struct Curl_easy *data,
                                              const char *userp,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_gss_init_sec_context`

```

  major_status = Curl_gss_init_sec_context(data,
                                           &minor_status,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_gss_log_error`

```
    if(GSS_ERROR(major_status)) {
      Curl_gss_log_error(data, "gss_import_name() failed: ",
                         major_status, minor_status);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Curl_krb5_mech_oid`

```
                                           krb5->spn,
                                           &Curl_krb5_mech_oid,
                                ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `can`

```

  /* Process the maximum message size the server can receive */
  if(max_size > 0) {
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `challenge`

```
 *                        is enabled.
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `char`

```
CURLcode Curl_auth_create_gssapi_user_message(struct Curl_easy *data,
                                              const char *userp,
               ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `chlg`

```
 *                        is enabled.
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `clean`

```
/*
 * Curl_auth_cleanup_gssapi()
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `cleaned`

```
 *
 * krb5     [in/out] - The Kerberos 5 data struct being cleaned up.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `client`

```

  /* Populate the message with the security layer and client supported receive
     message size. */
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `com`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `const`

```
CURLcode Curl_auth_create_gssapi_user_message(struct Curl_easy *data,
                                              const char *userp,
               ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `context`

```

  major_status = Curl_gss_init_sec_context(data,
                                           &minor_status,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `curl_gssapi`

```
#include "urldata.h"
#include "curl_gssapi.h"
#include "sendf.h"
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `curl_memory`

```
/* The last #include files should be: */
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `curl_printf`

```
#include "sendf.h"
#include "curl_printf.h"

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `curl_sasl`

```
#include "vauth/vauth.h"
#include "curl_sasl.h"
#include "urldata.h"
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## D

### `Daniel`

```
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Decrypt`

```

  /* Decrypt the inbound challenge and obtain the qop */
  major_status = gss_unwrap(&minor_status, krb5->context, &input_token,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `daniel`

```
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `data`

```
#include "curl_sasl.h"
#include "urldata.h"
#include "curl_gssapi.h"
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `defined`

```

#if defined(HAVE_GSSAPI) && defined(USE_KERBEROS5)

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## E

### `Encrypt`

```

  /* Encrypt the data */
  major_status = gss_wrap(&minor_status, krb5->context, 0,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Ensure`

```

  /* Ensure we have a valid challenge message */
  if(!Curl_bufref_len(chlg)) {
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Extract`

```

  /* Extract the security layer and the maximum message size */
  indata = output_token.value;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `else`

```
  }
  else
    Curl_bufref_set(out, mutual_auth? "": NULL, 0, NULL);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `empty`

```
    if(!Curl_bufref_len(chlg)) {
      infof(data, "GSSAPI handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `enabled`

```
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is enabled.
 * chlg        [in]     - Optiona...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `encoded`

```
 *
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `encrypting`

```
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encrypting data, we tell th...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `endif`

```

#endif /* HAVE_GSSAPI && USE_KERBEROS5 */

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `evaluate`

```
 *
 * This is used to evaluate if GSSAPI (Kerberos V5) is supported.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## F

### `Flag`

```
 * host        [in[     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Free`

```

  /* Free the challenge as it is not required anymore */
  gss_release_buffer(&unused_status, &output_token);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `fail`

```
    if(GSS_ERROR(major_status)) {
      Curl_gss_log_error(data, "gss_import_name() failed: ",
                         major_status, minor_status);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `failed`

```
    if(GSS_ERROR(major_status)) {
      Curl_gss_log_error(data, "gss_import_name() failed: ",
                         major_status, minor_status);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `failure`

```
    if(!Curl_bufref_len(chlg)) {
      infof(data, "GSSAPI handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `files`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `for`

```
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `free`

```

      free(spn);

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## G

### `GSS`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `GSSAPI`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `GSSAUTH_P_NONE`

```
  /* Process the security layer */
  if(!(sec_layer & GSSAUTH_P_NONE)) {
    infof(data, "GSSAPI handshake failure (invalid security layer)");
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `GSS_C_EMPTY_BUFFER`

```
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `GSS_C_NO_BUFFER`

```
  if(krb5->context != GSS_C_NO_CONTEXT) {
    gss_delete_sec_context(&minor_status, &krb5->context, GSS_C_NO_BUFFER);
    krb5->context = GSS_C_NO_CON...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `GSS_C_NO_CHANNEL_BINDINGS`

```
                                           &Curl_krb5_mech_oid,
                                           GSS_C_NO_CHANNEL_BINDINGS,
                ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `GSS_C_NO_CONTEXT`

```
  /* Free our security context */
  if(krb5->context != GSS_C_NO_CONTEXT) {
    gss_delete_sec_context(&minor_status, &krb5->context, GSS_C_NO_BUFFER)...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `GSS_C_NO_NAME`

```
  /* Free the SPN */
  if(krb5->spn != GSS_C_NO_NAME) {
    gss_release_name(&minor_status, &krb5->spn);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `GSS_C_NT_HOSTBASED_SERVICE`

```
    major_status = gss_import_name(&minor_status, &spn_token,
                                   GSS_C_NT_HOSTBASED_SERVICE, &krb5->spn);
    if(GSS_E...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `GSS_C_QOP_DEFAULT`

```
  unsigned char *indata;
  gss_qop_t qop = GSS_C_QOP_DEFAULT;
  unsigned int sec_layer = 0;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `GSS_ERROR`

```
                                   GSS_C_NT_HOSTBASED_SERVICE, &krb5->spn);
    if(GSS_ERROR(major_status)) {
      Curl_gss_log_error(data, "gss_impo...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Generate`

```
  if(!krb5->spn) {
    /* Generate our SPN */
    char *spn = Curl_auth_build_spn(service, NULL, host);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `generate`

```
 *
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `given`

```

  /* If given, append the authorization identity. */

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `gss_buffer_desc`

```
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `gss_delete_sec_context`

```
  if(krb5->context != GSS_C_NO_CONTEXT) {
    gss_delete_sec_context(&minor_status, &krb5->context, GSS_C_NO_BUFFER);
    krb5->context = GSS_C_NO_CON...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `gss_import_name`

```
    /* Import the SPN */
    major_status = gss_import_name(&minor_status, &spn_token,
                                   GSS_C_NT_HOSTBASED_SERVICE, ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `gss_init_sec_context`

```

  major_status = Curl_gss_init_sec_context(data,
                                           &minor_status,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `gss_qop_t`

```
  unsigned char *indata;
  gss_qop_t qop = GSS_C_QOP_DEFAULT;
  unsigned int sec_layer = 0;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `gss_release_buffer`

```
    if(output_token.value)
      gss_release_buffer(&unused_status, &output_token);

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `gss_release_name`

```
  if(krb5->spn != GSS_C_NO_NAME) {
    gss_release_name(&minor_status, &krb5->spn);
    krb5->spn = GSS_C_NO_NAME;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `gss_unwrap`

```
  /* Decrypt the inbound challenge and obtain the qop */
  major_status = gss_unwrap(&minor_status, krb5->context, &input_token,
                     ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `gss_wrap`

```
  /* Encrypt the data */
  major_status = gss_wrap(&minor_status, krb5->context, 0,
                          GSS_C_QOP_DEFAULT, &input_token, NULL,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## H

### `HAVE_GSSAPI`

```

#if defined(HAVE_GSSAPI) && defined(USE_KERBEROS5)

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `handle`

```
 *
 * data        [in]     - The session handle.
 * userp       [in]     - The username.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `handshake`

```
    if(!Curl_bufref_len(chlg)) {
      infof(data, "GSSAPI handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `has`

```
  if(max_size > 0) {
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encryp...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `haxx`

```
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `host`

```
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in[     - The hostname.
 * mutual_auth [in]     - Flag spe...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `hostname`

```
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in[     - The hostname.
 * mutual_auth [in]     - Flag spe...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `hotmail`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `however`

```
  if(max_size > 0) {
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encryp...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `http`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Import`

```

    /* Import the SPN */
    major_status = gss_import_name(&minor_status, &spn_token,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `identity`

```
 * data    [in]     - The session handle.
 * authzid [in]     - The authorization identity if some.
 * chlg    [in]     - Optional challenge message.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `imap`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in[     - T...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `inbound`

```

  /* Decrypt the inbound challenge and obtain the qop */
  major_status = gss_unwrap(&minor_status, krb5->context, &input_token,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `indata`

```
  gss_buffer_desc output_token = GSS_C_EMPTY_BUFFER;
  unsigned char *indata;
  gss_qop_t qop = GSS_C_QOP_DEFAULT;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `infof`

```
    if(!Curl_bufref_len(chlg)) {
      infof(data, "GSSAPI handshake failure (empty challenge message)");
      return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `input`

```
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc output_token = GSS_C_EMPTY_BUF...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `input_token`

```
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc output_token = GSS_C_EMPTY_BUF...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `int`

```
#include "sendf.h"
#include "curl_printf.h"

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `invalid`

```
  if(output_token.length != 4) {
    infof(data, "GSSAPI handshake failure (invalid security data)");
    return CURLE_BAD_CONTENT_ENCODING;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Kerberos`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `kerberos5data`

```
                                              const struct bufref *chlg,
                                              struct kerberos5data *krb5,
   ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `krb5`

```
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [ou...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `last`

```

/* The last #include files should be: */
#include "curl_memory.h"
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `layer`

```
  gss_qop_t qop = GSS_C_QOP_DEFAULT;
  unsigned int sec_layer = 0;
  unsigned int max_size = 0;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `length`

```
    spn_token.value = spn;
    spn_token.length = strlen(spn);

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `library`

```
 *
 * Returns TRUE if Kerberos V5 is supported by the GSS-API library.
 */
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `long`

```

  /* Not 4 octets long so fail as per RFC4752 Section 3.1 */
  if(output_token.length != 4) {
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## M

### `Mechanism`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `major_status`

```
  CURLcode result = CURLE_OK;
  OM_uint32 major_status;
  OM_uint32 minor_status;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `malloc`

```
    messagelen += strlen(authzid);
  message = malloc(messagelen);
  if(!message)
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `max_size`

```
  unsigned int sec_layer = 0;
  unsigned int max_size = 0;

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `maximum`

```

  /* Extract the security layer and the maximum message size */
  indata = output_token.value;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `memcpy`

```
  if(authzid && *authzid)
    memcpy(message + 4, authzid, messagelen - 4);

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `message`

```
/*
 * Curl_auth_create_gssapi_user_message()
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `messagelen`

```
  CURLcode result = CURLE_OK;
  size_t messagelen = 0;
  unsigned char *message = NULL;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `minor_status`

```
  OM_uint32 major_status;
  OM_uint32 minor_status;
  OM_uint32 unused_status;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `modified`

```
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [ou...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `mutual`

```
 * host        [in[     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `mutual_auth`

```
 * host        [in[     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## N

### `NULL`

```
    /* Generate our SPN */
    char *spn = Curl_auth_build_spn(service, NULL, host);
    if(!spn)
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `None`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Not`

```

  /* Not 4 octets long so fail as per RFC4752 Section 3.1 */
  if(output_token.length != 4) {
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `not`

```
 * host        [in[     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## O

### `OM_uint32`

```
  CURLcode result = CURLE_OK;
  OM_uint32 major_status;
  OM_uint32 minor_status;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Optional`

```
 *                        is enabled.
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `obtain`

```

  /* Decrypt the inbound challenge and obtain the qop */
  major_status = gss_unwrap(&minor_status, krb5->context, &input_token,
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `octets`

```

  /* Not 4 octets long so fail as per RFC4752 Section 3.1 */
  if(output_token.length != 4) {
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `one`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `our`

```
  if(!krb5->spn) {
    /* Generate our SPN */
    char *spn = Curl_auth_build_spn(service, NULL, host);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `out`

```
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [ou...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `output`

```
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc output_token = GSS_C_EMPTY_BUFFER;

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `output_token`

```
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc output_token = GSS_C_EMPTY_BUFFER;

```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## P

### `Parameters`

```
 *
 * Parameters: None
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Populate`

```

    /* Populate the SPN structure */
    spn_token.value = spn;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Process`

```

  /* Process the security layer */
  if(!(sec_layer & GSSAUTH_P_NONE)) {
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `passwdp`

```
 * userp       [in]     - The username.
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `password`

```
 * userp       [in]     - The username.
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, ...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `per`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `pop`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in[     - T...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## Q

### `qop`

```
  unsigned char *indata;
  gss_qop_t qop = GSS_C_QOP_DEFAULT;
  unsigned int sec_layer = 0;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## R

### `RFC4752`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Return`

```
 *
 * Returns TRUE if Kerberos V5 is supported by the GSS-API library.
 */
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Returns`

```
 *
 * Returns TRUE if Kerberos V5 is supported by the GSS-API library.
 */
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `ready`

```
 *
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `receive`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `recipient`

```
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `require`

```

  /* Free the challenge as it is not required anymore */
  gss_release_buffer(&unused_status, &output_token);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `required`

```

  /* Free the challenge as it is not required anymore */
  gss_release_buffer(&unused_status, &output_token);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `response`

```

  /* Return the response. */
  result = Curl_bufref_memdup(out, output_token.value, output_token.length);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `result`

```
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [out]    - The result storage.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `return`

```
{
  return TRUE;
}
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## S

### `SASL`

```
 *
 * RFC4752 The Kerberos V5 ("GSSAPI") SASL Mechanism
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `SPN`

```
  if(!krb5->spn) {
    /* Generate our SPN */
    char *spn = Curl_auth_build_spn(service, NULL, host);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Section`

```

  /* Not 4 octets long so fail as per RFC4752 Section 3.1 */
  if(output_token.length != 4) {
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Setup`

```

  /* Setup the challenge "input" security buffer */
  input_token.value = (void *) Curl_bufref_ptr(chlg);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Stenberg`

```
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `Steve`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `sec_layer`

```
  gss_qop_t qop = GSS_C_QOP_DEFAULT;
  unsigned int sec_layer = 0;
  unsigned int max_size = 0;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `security`

```
/*
 * Curl_auth_create_gssapi_security_message()
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `sendf`

```
#include "curl_gssapi.h"
#include "sendf.h"
#include "curl_printf.h"
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `sending`

```
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `server`

```

  /* Process the maximum message size the server can receive */
  if(max_size > 0) {
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `service`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in[     - T...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `session`

```
 *
 * data        [in]     - The session handle.
 * userp       [in]     - The username.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `size`

```
  CURLcode result = CURLE_OK;
  size_t messagelen = 0;
  unsigned char *message = NULL;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `size_t`

```
  CURLcode result = CURLE_OK;
  size_t messagelen = 0;
  unsigned char *message = NULL;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `smtp`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in[     - T...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `some`

```
 * data    [in]     - The session handle.
 * authzid [in]     - The authorization identity if some.
 * chlg    [in]     - Optional challenge message.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `specific`

```
 *
 * This is used to clean up the GSSAPI (Kerberos V5) specific data.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `specifying`

```
 * host        [in[     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `spn`

```
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `spn_token`

```
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
  gss_buffer_desc input_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `steve_holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `storage`

```
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [out]    - The result storage.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `strlen`

```
    spn_token.value = spn;
    spn_token.length = strlen(spn);

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `struct`

```
 * chlg        [in]     - Optional challenge message.
 * krb5        [in/out] - The Kerberos 5 data struct being used and modified.
 * out         [ou...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `structure`

```

    /* Populate the SPN structure */
    spn_token.value = spn;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `success`

```
 *
 * Returns CURLE_OK on success.
 */
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `such`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in[     - T...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `support`

```
/*
 * Curl_auth_is_gssapi_supported()
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `supported`

```
/*
 * Curl_auth_is_gssapi_supported()
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `supports`

```
  if(max_size > 0) {
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encryp...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## T

### `TRUE`

```
 *
 * Returns TRUE if Kerberos V5 is supported by the GSS-API library.
 */
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `tell`

```
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encrypting data, we tell th...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `token`

```
 *
 * This is used to generate an already encoded GSSAPI (Kerberos V5) user token
 * message ready for sending to the recipient.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `told`

```
  if(max_size > 0) {
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encryp...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `type`

```
 * passwdp     [in]     - The user's password.
 * service     [in]     - The service type such as http, smtp, pop or imap.
 * host        [in[     - T...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## U

### `USE_KERBEROS5`

```

#if defined(HAVE_GSSAPI) && defined(USE_KERBEROS5)

```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `unless`

```
    /* The server has told us it supports a maximum receive buffer, however, as
       we do not require one unless we are encrypting data, we tell th...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `unsigned`

```
  size_t messagelen = 0;
  unsigned char *message = NULL;
  OM_uint32 major_status;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `unused_status`

```
  OM_uint32 minor_status;
  OM_uint32 unused_status;
  gss_buffer_desc spn_token = GSS_C_EMPTY_BUFFER;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `urldata`

```
#include "curl_sasl.h"
#include "urldata.h"
#include "curl_gssapi.h"
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `used`

```
 *
 * This is used to evaluate if GSSAPI (Kerberos V5) is supported.
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `user`

```
/*
 * Curl_auth_create_gssapi_user_message()
 *
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `username`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username.
 * passwdp     [in]     - The user's password.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `userp`

```
 * data        [in]     - The session handle.
 * userp       [in]     - The username.
 * passwdp     [in]     - The user's password.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## V

### `valid`

```

  /* Ensure we have a valid challenge message */
  if(!Curl_bufref_len(chlg)) {
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `value`

```
    /* Populate the SPN structure */
    spn_token.value = spn;
    spn_token.length = strlen(spn);
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `vauth`

```

#include "vauth/vauth.h"
#include "curl_sasl.h"
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `void`

```
 */
bool Curl_auth_is_gssapi_supported(void)
{
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `whether`

```
 * host        [in[     - The hostname.
 * mutual_auth [in]     - Flag specifying whether or not mutual authentication
 *                        is en...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `with`

```

  /* Populate the message with the security layer and client supported receive
     message size. */
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](krb5_gssapi_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


## Z

### `zero`

```
       we do not require one unless we are encrypting data, we tell the server
       our receive buffer is zero. */
    max_size = 0;
```

[↑ Back to docs](krb5_gssapi_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
