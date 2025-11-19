# Keywords Index: vauth.h

**Source:** `third_party/curl/lib/vauth/vauth.h`
**Total Keywords:** 208

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vauth_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_h_docs.md)

### `authcid`

```
CURLcode Curl_auth_create_plain_message(const char *authzid,
                                        const char *authcid,
                            ...
```

[↑ Back to docs](vauth_h_docs.md)

### `authentication`

```
/*
 * Curl_auth_allowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
```

[↑ Back to docs](vauth_h_docs.md)

### `authzid`

```
/* This is used to generate a PLAIN cleartext message */
CURLcode Curl_auth_create_plain_message(const char *authzid,
                                ...
```

[↑ Back to docs](vauth_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_h_docs.md)


## B

### `base64`

```

/* This is used to generate a base64 encoded DIGEST-MD5 response message */
CURLcode Curl_auth_create_digest_md5_message(struct Curl_easy *data,
```

[↑ Back to docs](vauth_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vauth_h_docs.md)

### `bearer`

```
/* This is used to generate a base64 encoded OAuth 2.0 message */
CURLcode Curl_auth_create_oauth_bearer_message(const char *user,
                   ...
```

[↑ Back to docs](vauth_h_docs.md)

### `bool`

```
 */
bool Curl_auth_allowed_to_host(struct Curl_easy *data);

```

[↑ Back to docs](vauth_h_docs.md)

### `bufref`

```

#include "bufref.h"

```

[↑ Back to docs](vauth_h_docs.md)

### `build`

```

/* This is used to build a SPN string */
#if !defined(USE_WINDOWS_SSPI)
```

[↑ Back to docs](vauth_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_h_docs.md)

### `CRAM`

```
#ifndef CURL_DISABLE_DIGEST_AUTH
/* This is used to generate a CRAM-MD5 response message */
CURLcode Curl_auth_create_cram_md5_message(const struct bu...
```

[↑ Back to docs](vauth_h_docs.md)

### `CURL_DISABLE_DIGEST_AUTH`

```

#if !defined(CURL_DISABLE_DIGEST_AUTH)
struct digestdata;
```

[↑ Back to docs](vauth_h_docs.md)

### `CURLcode`

```
/* This is used to generate a PLAIN cleartext message */
CURLcode Curl_auth_create_plain_message(const char *authzid,
                                ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_allowed_to_host`

```
/*
 * Curl_auth_allowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_build_spn`

```
#if !defined(USE_WINDOWS_SSPI)
char *Curl_auth_build_spn(const char *service, const char *host,
                          const char *realm);
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_cleanup_gssapi`

```
/* This is used to clean up the GSSAPI specific data */
void Curl_auth_cleanup_gssapi(struct kerberos5data *krb5);
#endif /* USE_KERBEROS5 */
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_cleanup_ntlm`

```
/* This is used to clean up the NTLM specific data */
void Curl_auth_cleanup_ntlm(struct ntlmdata *ntlm);
#endif /* USE_NTLM */
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_cleanup_spnego`

```
/* This is used to clean up the SPNEGO specific data */
void Curl_auth_cleanup_spnego(struct negotiatedata *nego);

```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_cram_md5_message`

```
/* This is used to generate a CRAM-MD5 response message */
CURLcode Curl_auth_create_cram_md5_message(const struct bufref *chlg,
                     ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_digest_http_message`

```
/* This is used to generate an HTTP DIGEST response message */
CURLcode Curl_auth_create_digest_http_message(struct Curl_easy *data,
                 ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_digest_md5_message`

```
/* This is used to generate a base64 encoded DIGEST-MD5 response message */
CURLcode Curl_auth_create_digest_md5_message(struct Curl_easy *data,
     ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_external_message`

```
/* This is used to generate an EXTERNAL cleartext message */
void Curl_auth_create_external_message(const char *user, struct bufref *out);

```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_gssapi_security_message`

```
   token message */
CURLcode Curl_auth_create_gssapi_security_message(struct Curl_easy *data,
                                                  const ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_gssapi_user_message`

```
   message */
CURLcode Curl_auth_create_gssapi_user_message(struct Curl_easy *data,
                                              const char *userp,
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_login_message`

```
/* This is used to generate a LOGIN cleartext message */
void Curl_auth_create_login_message(const char *value, struct bufref *out);

```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_ntlm_type1_message`

```
/* This is used to generate a base64 encoded NTLM type-1 message */
CURLcode Curl_auth_create_ntlm_type1_message(struct Curl_easy *data,
             ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_ntlm_type3_message`

```
/* This is used to generate a base64 encoded NTLM type-3 message */
CURLcode Curl_auth_create_ntlm_type3_message(struct Curl_easy *data,
             ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_oauth_bearer_message`

```
/* This is used to generate a base64 encoded OAuth 2.0 message */
CURLcode Curl_auth_create_oauth_bearer_message(const char *user,
                   ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_plain_message`

```
/* This is used to generate a PLAIN cleartext message */
CURLcode Curl_auth_create_plain_message(const char *authzid,
                                ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_spnego_message`

```
   message */
CURLcode Curl_auth_create_spnego_message(struct negotiatedata *nego,
                                         char **outptr, size_t *out...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_create_xoauth_bearer_message`

```
/* This is used to generate a base64 encoded XOAuth 2.0 message */
CURLcode Curl_auth_create_xoauth_bearer_message(const char *user,
                 ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_decode_digest_http_message`

```
/* This is used to decode an HTTP DIGEST challenge message */
CURLcode Curl_auth_decode_digest_http_message(const char *chlg,
                        ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_decode_ntlm_type2_message`

```
/* This is used to decode a base64 encoded NTLM type-2 message */
CURLcode Curl_auth_decode_ntlm_type2_message(struct Curl_easy *data,
               ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_decode_spnego_message`

```
   message */
CURLcode Curl_auth_decode_spnego_message(struct Curl_easy *data,
                                         const char *user,
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_digest_cleanup`

```
/* This is used to clean up the digest specific data */
void Curl_auth_digest_cleanup(struct digestdata *digest);
#endif /* !CURL_DISABLE_DIGEST_AUTH ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_gsasl_cleanup`

```
/* This is used to clean up the gsasl specific data */
void Curl_auth_gsasl_cleanup(struct gsasldata *digest);
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_gsasl_is_supported`

```
/* This is used to evaluate if MECH is supported by gsasl */
bool Curl_auth_gsasl_is_supported(struct Curl_easy *data,
                               ...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_gsasl_start`

```
/* This is used to start a gsasl method */
CURLcode Curl_auth_gsasl_start(struct Curl_easy *data,
                               const char *userp,
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_gsasl_token`

```
/* This is used to process and generate a new SASL token */
CURLcode Curl_auth_gsasl_token(struct Curl_easy *data,
                               cons...
```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_is_digest_supported`

```
/* This is used to evaluate if DIGEST is supported */
bool Curl_auth_is_digest_supported(void);

```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_is_gssapi_supported`

```
/* This is used to evaluate if GSSAPI (Kerberos V5) is supported */
bool Curl_auth_is_gssapi_supported(void);

```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_is_ntlm_supported`

```
/* This is used to evaluate if NTLM is supported */
bool Curl_auth_is_ntlm_supported(void);

```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_is_spnego_supported`

```
/* This is used to evaluate if SPNEGO (Negotiate) is supported */
bool Curl_auth_is_spnego_supported(void);

```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_auth_user_contains_domain`

```
/* This is used to test if the user contains a Windows domain name */
bool Curl_auth_user_contains_domain(const char *user);

```

[↑ Back to docs](vauth_h_docs.md)

### `Curl_easy`

```

struct Curl_easy;

```

[↑ Back to docs](vauth_h_docs.md)

### `can`

```
 * Curl_auth_allowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
 */
```

[↑ Back to docs](vauth_h_docs.md)

### `challenge`

```

/* This is used to decode an HTTP DIGEST challenge message */
CURLcode Curl_auth_decode_digest_http_message(const char *chlg,
```

[↑ Back to docs](vauth_h_docs.md)

### `char`

```
#if !defined(USE_WINDOWS_SSPI)
char *Curl_auth_build_spn(const char *service, const char *host,
                          const char *realm);
```

[↑ Back to docs](vauth_h_docs.md)

### `chlg`

```
/* This is used to generate a CRAM-MD5 response message */
CURLcode Curl_auth_create_cram_md5_message(const struct bufref *chlg,
                     ...
```

[↑ Back to docs](vauth_h_docs.md)

### `chlg64`

```
                                         const char *host,
                                         const char *chlg64,
                              ...
```

[↑ Back to docs](vauth_h_docs.md)

### `clean`

```

/* This is used to clean up the digest specific data */
void Curl_auth_digest_cleanup(struct digestdata *digest);
```

[↑ Back to docs](vauth_h_docs.md)

### `cleartext`

```

/* This is used to generate a PLAIN cleartext message */
CURLcode Curl_auth_create_plain_message(const char *authzid,
```

[↑ Back to docs](vauth_h_docs.md)

### `com`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `const`

```
#if !defined(USE_WINDOWS_SSPI)
char *Curl_auth_build_spn(const char *service, const char *host,
                          const char *realm);
```

[↑ Back to docs](vauth_h_docs.md)

### `contains`

```

/* This is used to test if the user contains a Windows domain name */
bool Curl_auth_user_contains_domain(const char *user);
```

[↑ Back to docs](vauth_h_docs.md)

### `cookies`

```
/*
 * Curl_auth_allowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
```

[↑ Back to docs](vauth_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vauth_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_h_docs.md)


## D

### `DIGEST`

```

#if !defined(CURL_DISABLE_DIGEST_AUTH)
struct digestdata;
```

[↑ Back to docs](vauth_h_docs.md)

### `data`

```
#if !defined(CURL_DISABLE_DIGEST_AUTH)
struct digestdata;
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `decode`

```

/* This is used to decode an HTTP DIGEST challenge message */
CURLcode Curl_auth_decode_digest_http_message(const char *chlg,
```

[↑ Back to docs](vauth_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_VAUTH_H
#define HEADER_CURL_VAUTH_H
/***************************************************************************
```

[↑ Back to docs](vauth_h_docs.md)

### `defined`

```

#if !defined(CURL_DISABLE_DIGEST_AUTH)
struct digestdata;
```

[↑ Back to docs](vauth_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_h_docs.md)

### `digest`

```
#if !defined(CURL_DISABLE_DIGEST_AUTH)
struct digestdata;
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `digestdata`

```
#if !defined(CURL_DISABLE_DIGEST_AUTH)
struct digestdata;
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vauth_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `domain`

```

/* This is used to test if the user contains a Windows domain name */
bool Curl_auth_user_contains_domain(const char *user);
```

[↑ Back to docs](vauth_h_docs.md)


## E

### `EXTERNAL`

```

/* This is used to generate an EXTERNAL cleartext message */
void Curl_auth_create_external_message(const char *user, struct bufref *out);
```

[↑ Back to docs](vauth_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `else`

```
                          const char *realm);
#else
TCHAR *Curl_auth_build_spn(const char *service, const char *host,
```

[↑ Back to docs](vauth_h_docs.md)

### `encoded`

```

/* This is used to generate a base64 encoded DIGEST-MD5 response message */
CURLcode Curl_auth_create_digest_md5_message(struct Curl_easy *data,
```

[↑ Back to docs](vauth_h_docs.md)

### `endif`

```
struct digestdata;
#endif

```

[↑ Back to docs](vauth_h_docs.md)

### `evaluate`

```

/* This is used to evaluate if DIGEST is supported */
bool Curl_auth_is_digest_supported(void);
```

[↑ Back to docs](vauth_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vauth_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vauth_h_docs.md)


## G

### `GSSAPI`

```

#if (defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)) && defined(USE_SPNEGO)
struct negotiatedata;
```

[↑ Back to docs](vauth_h_docs.md)

### `GSS_ERROR`

```
#if defined(USE_WINDOWS_SSPI)
#define GSS_ERROR(status) ((status) & 0x80000000)
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `generate`

```

/* This is used to generate a PLAIN cleartext message */
CURLcode Curl_auth_create_plain_message(const char *authzid,
```

[↑ Back to docs](vauth_h_docs.md)

### `gsasl`

```
#if defined(USE_GSASL)
struct gsasldata;
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `gsasldata`

```
#if defined(USE_GSASL)
struct gsasldata;
#endif
```

[↑ Back to docs](vauth_h_docs.md)


## H

### `HAVE_GSSAPI`

```

#if (defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)) && defined(USE_SPNEGO)
struct negotiatedata;
```

[↑ Back to docs](vauth_h_docs.md)

### `HEADER_CURL_VAUTH_H`

```
#ifndef HEADER_CURL_VAUTH_H
#define HEADER_CURL_VAUTH_H
```

[↑ Back to docs](vauth_h_docs.md)

### `HTTP`

```

/* This is used to decode an HTTP DIGEST challenge message */
CURLcode Curl_auth_decode_digest_http_message(const char *chlg,
```

[↑ Back to docs](vauth_h_docs.md)

### `Holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_h_docs.md)

### `host`

```
/*
 * Curl_auth_allowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
```

[↑ Back to docs](vauth_h_docs.md)

### `hotmail`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vauth_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `ifdef`

```

#ifdef USE_GSASL
/* This is used to evaluate if MECH is supported by gsasl */
```

[↑ Back to docs](vauth_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_VAUTH_H
#define HEADER_CURL_VAUTH_H
```

[↑ Back to docs](vauth_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `include`

```

#include <curl/curl.h>

```

[↑ Back to docs](vauth_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `Kerberos`

```
#if defined(USE_KERBEROS5)
/* This is used to evaluate if GSSAPI (Kerberos V5) is supported */
bool Curl_auth_is_gssapi_supported(void);
```

[↑ Back to docs](vauth_h_docs.md)

### `kerberos5data`

```
#if defined(USE_KERBEROS5)
struct kerberos5data;
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `krb5`

```
                                              const struct bufref *chlg,
                                              struct kerberos5data *krb5,
   ...
```

[↑ Back to docs](vauth_h_docs.md)


## L

### `LOGIN`

```

/* This is used to generate a LOGIN cleartext message */
void Curl_auth_create_login_message(const char *value, struct bufref *out);
```

[↑ Back to docs](vauth_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_h_docs.md)

### `long`

```
                                               const char *host,
                                               const long port,
                     ...
```

[↑ Back to docs](vauth_h_docs.md)


## M

### `MD5`

```
#ifndef CURL_DISABLE_DIGEST_AUTH
/* This is used to generate a CRAM-MD5 response message */
CURLcode Curl_auth_create_cram_md5_message(const struct bu...
```

[↑ Back to docs](vauth_h_docs.md)

### `MECH`

```
#ifdef USE_GSASL
/* This is used to evaluate if MECH is supported by gsasl */
bool Curl_auth_gsasl_is_supported(struct Curl_easy *data,
```

[↑ Back to docs](vauth_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_h_docs.md)

### `mech`

```
bool Curl_auth_gsasl_is_supported(struct Curl_easy *data,
                                  const char *mech,
                                  struct...
```

[↑ Back to docs](vauth_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_h_docs.md)

### `message`

```

/* This is used to generate a PLAIN cleartext message */
CURLcode Curl_auth_create_plain_message(const char *authzid,
```

[↑ Back to docs](vauth_h_docs.md)

### `method`

```
                                  struct gsasldata *gsasl);
/* This is used to start a gsasl method */
CURLcode Curl_auth_gsasl_start(struct Curl_easy...
```

[↑ Back to docs](vauth_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_h_docs.md)

### `mutual`

```
                                              const char *host,
                                              const bool mutual,
                     ...
```

[↑ Back to docs](vauth_h_docs.md)


## N

### `NTLM`

```

#if defined(USE_NTLM)
struct ntlmdata;
```

[↑ Back to docs](vauth_h_docs.md)

### `Negotiate`

```
#if defined(USE_SPNEGO)
/* This is used to evaluate if SPNEGO (Negotiate) is supported */
bool Curl_auth_is_spnego_supported(void);
```

[↑ Back to docs](vauth_h_docs.md)

### `name`

```

/* This is used to test if the user contains a Windows domain name */
bool Curl_auth_user_contains_domain(const char *user);
```

[↑ Back to docs](vauth_h_docs.md)

### `nego`

```
#if (defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)) && defined(USE_SPNEGO)
struct negotiatedata;
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `negotiatedata`

```
#if (defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)) && defined(USE_SPNEGO)
struct negotiatedata;
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `new`

```

/* This is used to process and generate a new SASL token */
CURLcode Curl_auth_gsasl_token(struct Curl_easy *data,
```

[↑ Back to docs](vauth_h_docs.md)

### `ntlm`

```
#if defined(USE_NTLM)
struct ntlmdata;
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `ntlmdata`

```
#if defined(USE_NTLM)
struct ntlmdata;
#endif
```

[↑ Back to docs](vauth_h_docs.md)


## O

### `OAuth`

```

/* This is used to generate a base64 encoded OAuth 2.0 message */
CURLcode Curl_auth_create_oauth_bearer_message(const char *user,
```

[↑ Back to docs](vauth_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_h_docs.md)

### `other`

```
/*
 * Curl_auth_allowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
```

[↑ Back to docs](vauth_h_docs.md)

### `out`

```
                                        const char *passwd,
                                        struct bufref *out);

```

[↑ Back to docs](vauth_h_docs.md)

### `outlen`

```
                                              struct digestdata *digest,
                                              char **outptr, size_t *outlen);...
```

[↑ Back to docs](vauth_h_docs.md)

### `outptr`

```
                                              struct digestdata *digest,
                                              char **outptr, size_t *outlen);...
```

[↑ Back to docs](vauth_h_docs.md)


## P

### `PLAIN`

```

/* This is used to generate a PLAIN cleartext message */
CURLcode Curl_auth_create_plain_message(const char *authzid,
```

[↑ Back to docs](vauth_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](vauth_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_h_docs.md)

### `passwd`

```
                                        const char *authcid,
                                        const char *passwd,
                             ...
```

[↑ Back to docs](vauth_h_docs.md)

### `passwdp`

```
                                           const char *userp,
                                           const char *passwdp,
                        ...
```

[↑ Back to docs](vauth_h_docs.md)

### `password`

```
                                         const char *user,
                                         const char *password,
                            ...
```

[↑ Back to docs](vauth_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vauth_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vauth_h_docs.md)

### `port`

```

/* This is used to evaluate if DIGEST is supported */
bool Curl_auth_is_digest_supported(void);
```

[↑ Back to docs](vauth_h_docs.md)

### `process`

```

/* This is used to process and generate a new SASL token */
CURLcode Curl_auth_gsasl_token(struct Curl_easy *data,
```

[↑ Back to docs](vauth_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_h_docs.md)


## R

### `realm`

```
char *Curl_auth_build_spn(const char *service, const char *host,
                          const char *realm);
#else
```

[↑ Back to docs](vauth_h_docs.md)

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_h_docs.md)

### `request`

```
                                              const char *passwdp,
                                              const unsigned char *request,
       ...
```

[↑ Back to docs](vauth_h_docs.md)

### `response`

```
#ifndef CURL_DISABLE_DIGEST_AUTH
/* This is used to generate a CRAM-MD5 response message */
CURLcode Curl_auth_create_cram_md5_message(const struct bu...
```

[↑ Back to docs](vauth_h_docs.md)


## S

### `SASL`

```

#if defined(USE_GSASL)
struct gsasldata;
```

[↑ Back to docs](vauth_h_docs.md)

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `SPN`

```

#if (defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)) && defined(USE_SPNEGO)
struct negotiatedata;
```

[↑ Back to docs](vauth_h_docs.md)

### `SPNEGO`

```

#if (defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)) && defined(USE_SPNEGO)
struct negotiatedata;
```

[↑ Back to docs](vauth_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vauth_h_docs.md)

### `Steve`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `security`

```

/* This is used to generate a base64 encoded GSSAPI (Kerberos V5) security
   token message */
```

[↑ Back to docs](vauth_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_h_docs.md)

### `sensitive`

```
 * Curl_auth_allowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
 */
```

[↑ Back to docs](vauth_h_docs.md)

### `sent`

```
 * Curl_auth_allowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
 */
```

[↑ Back to docs](vauth_h_docs.md)

### `service`

```
#if !defined(USE_WINDOWS_SSPI)
char *Curl_auth_build_spn(const char *service, const char *host,
                          const char *realm);
```

[↑ Back to docs](vauth_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_h_docs.md)

### `size_t`

```
                                              struct digestdata *digest,
                                              char **outptr, size_t *outlen);...
```

[↑ Back to docs](vauth_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_h_docs.md)

### `specific`

```

/* This is used to clean up the digest specific data */
void Curl_auth_digest_cleanup(struct digestdata *digest);
```

[↑ Back to docs](vauth_h_docs.md)

### `start`

```
                                  struct gsasldata *gsasl);
/* This is used to start a gsasl method */
CURLcode Curl_auth_gsasl_start(struct Curl_easy...
```

[↑ Back to docs](vauth_h_docs.md)

### `status`

```
#if defined(USE_WINDOWS_SSPI)
#define GSS_ERROR(status) ((status) & 0x80000000)
#endif
```

[↑ Back to docs](vauth_h_docs.md)

### `steve_holme`

```
 *
 * Copyright (C) Steve Holme, <steve_holme@hotmail.com>.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `still`

```
 * Curl_auth_allowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
 */
```

[↑ Back to docs](vauth_h_docs.md)

### `string`

```

/* This is used to build a SPN string */
#if !defined(USE_WINDOWS_SSPI)
```

[↑ Back to docs](vauth_h_docs.md)

### `struct`

```

struct Curl_easy;

```

[↑ Back to docs](vauth_h_docs.md)

### `supported`

```

/* This is used to evaluate if DIGEST is supported */
bool Curl_auth_is_digest_supported(void);
```

[↑ Back to docs](vauth_h_docs.md)


## T

### `TCHAR`

```
#else
TCHAR *Curl_auth_build_spn(const char *service, const char *host,
                           const char *realm);
```

[↑ Back to docs](vauth_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_h_docs.md)

### `tells`

```
/*
 * Curl_auth_allowed_to_host() tells if authentication, cookies or other
 * "sensitive data" can (still) be sent to this host.
```

[↑ Back to docs](vauth_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_h_docs.md)

### `test`

```

/* This is used to test if the user contains a Windows domain name */
bool Curl_auth_user_contains_domain(const char *user);
```

[↑ Back to docs](vauth_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_h_docs.md)

### `token`

```

/* This is used to process and generate a new SASL token */
CURLcode Curl_auth_gsasl_token(struct Curl_easy *data,
```

[↑ Back to docs](vauth_h_docs.md)

### `type`

```

/* This is used to generate a base64 encoded NTLM type-1 message */
CURLcode Curl_auth_create_ntlm_type1_message(struct Curl_easy *data,
```

[↑ Back to docs](vauth_h_docs.md)

### `type2`

```
/* This is used to decode a base64 encoded NTLM type-2 message */
CURLcode Curl_auth_decode_ntlm_type2_message(struct Curl_easy *data,
               ...
```

[↑ Back to docs](vauth_h_docs.md)


## U

### `USE_GSASL`

```

#if defined(USE_GSASL)
struct gsasldata;
```

[↑ Back to docs](vauth_h_docs.md)

### `USE_KERBEROS5`

```

#if defined(USE_KERBEROS5)
struct kerberos5data;
```

[↑ Back to docs](vauth_h_docs.md)

### `USE_NTLM`

```

#if defined(USE_NTLM)
struct ntlmdata;
```

[↑ Back to docs](vauth_h_docs.md)

### `USE_SPNEGO`

```

#if (defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)) && defined(USE_SPNEGO)
struct negotiatedata;
```

[↑ Back to docs](vauth_h_docs.md)

### `USE_WINDOWS_SSPI`

```

#if (defined(HAVE_GSSAPI) || defined(USE_WINDOWS_SSPI)) && defined(USE_SPNEGO)
struct negotiatedata;
```

[↑ Back to docs](vauth_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vauth_h_docs.md)

### `unsigned`

```
                                              const char *passwdp,
                                              const unsigned char *request,
       ...
```

[↑ Back to docs](vauth_h_docs.md)

### `uri`

```
                                              const unsigned char *request,
                                              const unsigned char *uri,
  ...
```

[↑ Back to docs](vauth_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_h_docs.md)

### `used`

```

/* This is used to build a SPN string */
#if !defined(USE_WINDOWS_SSPI)
```

[↑ Back to docs](vauth_h_docs.md)

### `user`

```

/* This is used to test if the user contains a Windows domain name */
bool Curl_auth_user_contains_domain(const char *user);
```

[↑ Back to docs](vauth_h_docs.md)

### `userp`

```
CURLcode Curl_auth_create_cram_md5_message(const struct bufref *chlg,
                                           const char *userp,
                  ...
```

[↑ Back to docs](vauth_h_docs.md)


## V

### `value`

```
/* This is used to generate a LOGIN cleartext message */
void Curl_auth_create_login_message(const char *value, struct bufref *out);

```

[↑ Back to docs](vauth_h_docs.md)

### `void`

```
/* This is used to generate a LOGIN cleartext message */
void Curl_auth_create_login_message(const char *value, struct bufref *out);

```

[↑ Back to docs](vauth_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vauth_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vauth_h_docs.md)

### `Windows`

```

/* This is used to test if the user contains a Windows domain name */
bool Curl_auth_user_contains_domain(const char *user);
```

[↑ Back to docs](vauth_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vauth_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vauth_h_docs.md)


## X

### `XOAuth`

```

/* This is used to generate a base64 encoded XOAuth 2.0 message */
CURLcode Curl_auth_create_xoauth_bearer_message(const char *user,
```

[↑ Back to docs](vauth_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vauth_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vauth_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
