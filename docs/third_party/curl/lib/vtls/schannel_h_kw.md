# Keywords Index: schannel.h

**Source:** `third_party/curl/lib/vtls/schannel.h`
**Total Keywords:** 152

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_h_docs.md)

### `And`

```
 * Or in case of ldap.c, it was included via <winldap.h>.
 * And since <wincrypt.h> has this:
 *   #define X509_NAME  ((LPCSTR) 7)
```

[↑ Back to docs](schannel_h_docs.md)

### `above`

```

/* <wincrypt.h> has been included via the above <schnlsp.h>.
 * Or in case of ldap.c, it was included via <winldap.h>.
```

[↑ Back to docs](schannel_h_docs.md)

### `all`

```
 *
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
```

[↑ Back to docs](schannel_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_h_docs.md)

### `anything`

```
#endif
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](schannel_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_h_docs.md)


## B

### `BoringSSL`

```
#include <wincrypt.h>
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
```

[↑ Back to docs](schannel_h_docs.md)

### `base`

```
 *
 * And in BoringSSL's <openssl/base.h> there is:
 *  typedef struct X509_name_st X509_NAME;
```

[↑ Back to docs](schannel_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_h_docs.md)

### `been`

```

/* <wincrypt.h> has been included via the above <schnlsp.h>.
 * Or in case of ldap.c, it was included via <winldap.h>.
```

[↑ Back to docs](schannel_h_docs.md)

### `before`

```
#endif
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](schannel_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_h_docs.md)

### `CURLcode`

```

CURLcode Curl_verify_host(struct Curl_cfilter *cf,
                          struct Curl_easy *data);
```

[↑ Back to docs](schannel_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_h_docs.md)

### `Curl_cfilter`

```

CURLcode Curl_verify_host(struct Curl_cfilter *cf,
                          struct Curl_easy *data);
```

[↑ Back to docs](schannel_h_docs.md)

### `Curl_easy`

```
CURLcode Curl_verify_host(struct Curl_cfilter *cf,
                          struct Curl_easy *data);

```

[↑ Back to docs](schannel_h_docs.md)

### `Curl_ssl`

```

extern const struct Curl_ssl Curl_ssl_schannel;

```

[↑ Back to docs](schannel_h_docs.md)

### `Curl_ssl_schannel`

```

extern const struct Curl_ssl Curl_ssl_schannel;

```

[↑ Back to docs](schannel_h_docs.md)

### `Curl_verify_certificate`

```

CURLcode Curl_verify_certificate(struct Curl_cfilter *cf,
                                 struct Curl_easy *data);
```

[↑ Back to docs](schannel_h_docs.md)

### `Curl_verify_host`

```

CURLcode Curl_verify_host(struct Curl_cfilter *cf,
                          struct Curl_easy *data);
```

[↑ Back to docs](schannel_h_docs.md)

### `case`

```
/* <wincrypt.h> has been included via the above <schnlsp.h>.
 * Or in case of ldap.c, it was included via <winldap.h>.
 * And since <wincrypt.h> has t...
```

[↑ Back to docs](schannel_h_docs.md)

### `cause`

```
 *
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
```

[↑ Back to docs](schannel_h_docs.md)

### `cfilters`

```

#include "cfilters.h"
#include "urldata.h"
```

[↑ Back to docs](schannel_h_docs.md)

### `conflicting`

```
#include <wincrypt.h>
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
```

[↑ Back to docs](schannel_h_docs.md)

### `const`

```

extern const struct Curl_ssl Curl_ssl_schannel;

```

[↑ Back to docs](schannel_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `could`

```
#endif
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](schannel_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `curl_setup`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](schannel_h_docs.md)

### `curl_sspi`

```
#include <schannel.h>
#include "curl_sspi.h"

```

[↑ Back to docs](schannel_h_docs.md)


## D

### `Daniel`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `daniel`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `data`

```
#include "cfilters.h"
#include "urldata.h"

```

[↑ Back to docs](schannel_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SCHANNEL_H
#define HEADER_CURL_SCHANNEL_H
/***************************************************************************
```

[↑ Back to docs](schannel_h_docs.md)

### `defined`

```
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
```

[↑ Back to docs](schannel_h_docs.md)

### `defines`

```
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
 * (and only here...
```

[↑ Back to docs](schannel_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_h_docs.md)

### `disable`

```
#pragma warning(push)
#pragma warning(disable: 4201)
#endif
```

[↑ Back to docs](schannel_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `endif`

```
#pragma warning(disable: 4201)
#endif
#include <subauth.h>
```

[↑ Back to docs](schannel_h_docs.md)

### `errors`

```
 *
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
```

[↑ Back to docs](schannel_h_docs.md)

### `etc`

```
 *  typedef struct X509_name_st X509_NAME;
 *  etc.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `extern`

```

extern const struct Curl_ssl Curl_ssl_schannel;

```

[↑ Back to docs](schannel_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_h_docs.md)

### `for`

```
#endif
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](schannel_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](schannel_h_docs.md)


## H

### `HEADER_CURL_SCHANNEL_H`

```
#ifndef HEADER_CURL_SCHANNEL_H
#define HEADER_CURL_SCHANNEL_H
```

[↑ Back to docs](schannel_h_docs.md)

### `Hoersken`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_h_docs.md)

### `has`

```

/* <wincrypt.h> has been included via the above <schnlsp.h>.
 * Or in case of ldap.c, it was included via <winldap.h>.
```

[↑ Back to docs](schannel_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_h_docs.md)

### `haxx`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `here`

```
 *
 * And in BoringSSL's <openssl/base.h> there is:
 *  typedef struct X509_name_st X509_NAME;
```

[↑ Back to docs](schannel_h_docs.md)

### `hoersken`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](schannel_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `ifdef`

```

#ifdef USE_SCHANNEL

```

[↑ Back to docs](schannel_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SCHANNEL_H
#define HEADER_CURL_SCHANNEL_H
```

[↑ Back to docs](schannel_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `include`

```
 ***************************************************************************/
#include "curl_setup.h"

```

[↑ Back to docs](schannel_h_docs.md)

### `included`

```
#endif
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](schannel_h_docs.md)

### `info`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_h_docs.md)


## J

### `just`

```
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
 * (and only here...
```

[↑ Back to docs](schannel_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `kinds`

```
 *
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
```

[↑ Back to docs](schannel_h_docs.md)


## L

### `LPCSTR`

```
 * And since <wincrypt.h> has this:
 *   #define X509_NAME  ((LPCSTR) 7)
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `ldap`

```
/* <wincrypt.h> has been included via the above <schnlsp.h>.
 * Or in case of ldap.c, it was included via <winldap.h>.
 * And since <wincrypt.h> has t...
```

[↑ Back to docs](schannel_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_h_docs.md)


## M

### `Marc`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_h_docs.md)

### `marc`

```
 *
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
```

[↑ Back to docs](schannel_h_docs.md)

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_h_docs.md)

### `must`

```
#endif
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](schannel_h_docs.md)


## O

### `OCSP_REQUEST`

```
#undef PKCS7_SIGNER_INFO
#undef OCSP_REQUEST
#undef OCSP_RESPONSE
```

[↑ Back to docs](schannel_h_docs.md)

### `OCSP_RESPONSE`

```
#undef OCSP_REQUEST
#undef OCSP_RESPONSE
#endif
```

[↑ Back to docs](schannel_h_docs.md)

### `OPENSSL_IS_BORINGSSL`

```
 */
#if defined(OPENSSL_IS_BORINGSSL)
# undef X509_NAME
```

[↑ Back to docs](schannel_h_docs.md)

### `OpenSSL`

```
#endif
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](schannel_h_docs.md)

### `only`

```
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
 * (and only here).
 */
```

[↑ Back to docs](schannel_h_docs.md)

### `openssl`

```
 *
 * And in BoringSSL's <openssl/base.h> there is:
 *  typedef struct X509_name_st X509_NAME;
```

[↑ Back to docs](schannel_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_h_docs.md)


## P

### `PKCS7_ISSUER_AND_SERIAL`

```
#undef X509_EXTENSIONS
#undef PKCS7_ISSUER_AND_SERIAL
#undef PKCS7_SIGNER_INFO
```

[↑ Back to docs](schannel_h_docs.md)

### `PKCS7_SIGNER_INFO`

```
#undef PKCS7_ISSUER_AND_SERIAL
#undef PKCS7_SIGNER_INFO
#undef OCSP_REQUEST
```

[↑ Back to docs](schannel_h_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](schannel_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_h_docs.md)

### `paste`

```
 *
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
```

[↑ Back to docs](schannel_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_h_docs.md)

### `pop`

```
#ifdef _MSC_VER
#pragma warning(pop)
#endif
```

[↑ Back to docs](schannel_h_docs.md)

### `pragma`

```
#ifdef _MSC_VER
#pragma warning(push)
#pragma warning(disable: 4201)
```

[↑ Back to docs](schannel_h_docs.md)

### `preprocessing`

```
 *
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
```

[↑ Back to docs](schannel_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_h_docs.md)

### `push`

```
#ifdef _MSC_VER
#pragma warning(push)
#pragma warning(disable: 4201)
```

[↑ Back to docs](schannel_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_h_docs.md)

### `Stenberg`

```
 * Copyright (C) Marc Hoersken, <info@marc-hoersken.de>, et al.
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `schannel`

```
#include <schnlsp.h>
#include <schannel.h>
#include "curl_sspi.h"
```

[↑ Back to docs](schannel_h_docs.md)

### `schnlsp`

```

#include <schnlsp.h>
#include <schannel.h>
```

[↑ Back to docs](schannel_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_h_docs.md)

### `since`

```
 * Or in case of ldap.c, it was included via <winldap.h>.
 * And since <wincrypt.h> has this:
 *   #define X509_NAME  ((LPCSTR) 7)
```

[↑ Back to docs](schannel_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_h_docs.md)

### `struct`

```
 * And in BoringSSL's <openssl/base.h> there is:
 *  typedef struct X509_name_st X509_NAME;
 *  etc.
```

[↑ Back to docs](schannel_h_docs.md)

### `subauth`

```
#endif
#include <subauth.h>
#ifdef _MSC_VER
```

[↑ Back to docs](schannel_h_docs.md)

### `symbols`

```
#include <wincrypt.h>
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
```

[↑ Back to docs](schannel_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_h_docs.md)

### `that`

```
#endif
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](schannel_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_h_docs.md)

### `there`

```
 *
 * And in BoringSSL's <openssl/base.h> there is:
 *  typedef struct X509_name_st X509_NAME;
```

[↑ Back to docs](schannel_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_h_docs.md)

### `those`

```
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
 * (and only here...
```

[↑ Back to docs](schannel_h_docs.md)

### `typedef`

```
 * And in BoringSSL's <openssl/base.h> there is:
 *  typedef struct X509_name_st X509_NAME;
 *  etc.
```

[↑ Back to docs](schannel_h_docs.md)


## U

### `USE_SCHANNEL`

```

#ifdef USE_SCHANNEL

```

[↑ Back to docs](schannel_h_docs.md)

### `USE_WIN32_CRYPTO`

```
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
```

[↑ Back to docs](schannel_h_docs.md)

### `Undefine`

```
#include <wincrypt.h>
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
```

[↑ Back to docs](schannel_h_docs.md)

### `undef`

```
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
#undef X509_EXTENSIONS
```

[↑ Back to docs](schannel_h_docs.md)

### `undefine`

```
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
 * (and only here...
```

[↑ Back to docs](schannel_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](schannel_h_docs.md)

### `urldata`

```
#include "cfilters.h"
#include "urldata.h"

```

[↑ Back to docs](schannel_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_h_docs.md)


## V

### `via`

```

/* <wincrypt.h> has been included via the above <schnlsp.h>.
 * Or in case of ldap.c, it was included via <winldap.h>.
```

[↑ Back to docs](schannel_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](schannel_h_docs.md)

### `Wincrypt`

```
#endif
/* Wincrypt must be included before anything that could include OpenSSL. */
#if defined(USE_WIN32_CRYPTO)
```

[↑ Back to docs](schannel_h_docs.md)

### `warning`

```
#ifdef _MSC_VER
#pragma warning(push)
#pragma warning(disable: 4201)
```

[↑ Back to docs](schannel_h_docs.md)

### `was`

```
/* <wincrypt.h> has been included via the above <schnlsp.h>.
 * Or in case of ldap.c, it was included via <winldap.h>.
 * And since <wincrypt.h> has t...
```

[↑ Back to docs](schannel_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](schannel_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](schannel_h_docs.md)

### `will`

```
 *
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
```

[↑ Back to docs](schannel_h_docs.md)

### `wincrypt`

```
#if defined(USE_WIN32_CRYPTO)
#include <wincrypt.h>
/* Undefine wincrypt conflicting symbols for BoringSSL. */
```

[↑ Back to docs](schannel_h_docs.md)

### `winldap`

```
/* <wincrypt.h> has been included via the above <schnlsp.h>.
 * Or in case of ldap.c, it was included via <winldap.h>.
 * And since <wincrypt.h> has t...
```

[↑ Back to docs](schannel_h_docs.md)


## X

### `X509_CERT_PAIR`

```
# undef X509_NAME
# undef X509_CERT_PAIR
# undef X509_EXTENSIONS
```

[↑ Back to docs](schannel_h_docs.md)

### `X509_EXTENSIONS`

```
#undef X509_NAME
#undef X509_EXTENSIONS
#undef PKCS7_ISSUER_AND_SERIAL
```

[↑ Back to docs](schannel_h_docs.md)

### `X509_NAME`

```
/* Undefine wincrypt conflicting symbols for BoringSSL. */
#undef X509_NAME
#undef X509_EXTENSIONS
```

[↑ Back to docs](schannel_h_docs.md)

### `X509_name_st`

```
 * And in BoringSSL's <openssl/base.h> there is:
 *  typedef struct X509_name_st X509_NAME;
 *  etc.
```

[↑ Back to docs](schannel_h_docs.md)

### `x509`

```
 * this will cause all kinds of C-preprocessing paste errors in
 * BoringSSL's <openssl/x509.h>: So just undefine those defines here
 * (and only here...
```

[↑ Back to docs](schannel_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](schannel_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](schannel_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
