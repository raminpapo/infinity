# Keywords Index: gtls.h

**Source:** `third_party/curl/lib/vtls/gtls.h`
**Total Keywords:** 151

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gtls_h_docs.md)

### `alpn`

```
                            struct ssl_peer *peer,
                            const unsigned char *alpn, size_t alpn_len,
                           ...
```

[↑ Back to docs](gtls_h_docs.md)

### `alpn_len`

```
                            struct ssl_peer *peer,
                            const unsigned char *alpn, size_t alpn_len,
                           ...
```

[↑ Back to docs](gtls_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `anchors`

```
  size_t refcount;
  BIT(trust_setup); /* x509 anchors + CRLs have been set up */
};
```

[↑ Back to docs](gtls_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_h_docs.md)


## B

### `BIT`

```
  size_t refcount;
  BIT(trust_setup); /* x509 anchors + CRLs have been set up */
};
```

[↑ Back to docs](gtls_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gtls_h_docs.md)

### `been`

```
  size_t refcount;
  BIT(trust_setup); /* x509 anchors + CRLs have been set up */
};
```

[↑ Back to docs](gtls_h_docs.md)


## C

### `CAfile`

```
  gnutls_certificate_credentials_t creds;
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared cre...
```

[↑ Back to docs](gtls_h_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_h_docs.md)

### `CRLs`

```
  size_t refcount;
  BIT(trust_setup); /* x509 anchors + CRLs have been set up */
};
```

[↑ Back to docs](gtls_h_docs.md)

### `CURLcode`

```

CURLcode Curl_gtls_shared_creds_create(struct Curl_easy *data,
                                       struct gtls_shared_creds **pcreds);
```

[↑ Back to docs](gtls_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_cfilter`

```
struct Curl_easy;
struct Curl_cfilter;
struct ssl_primary_config;
```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_easy`

```

struct Curl_easy;
struct Curl_cfilter;
```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_gtls_client_trust_setup`

```

CURLcode Curl_gtls_client_trust_setup(struct Curl_cfilter *cf,
                                      struct Curl_easy *data,
```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_gtls_ctx_init`

```

CURLcode Curl_gtls_ctx_init(struct gtls_ctx *gctx,
                            struct Curl_cfilter *cf,
```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_gtls_ctx_setup_cb`

```

typedef CURLcode Curl_gtls_ctx_setup_cb(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_gtls_shared_creds_create`

```

CURLcode Curl_gtls_shared_creds_create(struct Curl_easy *data,
                                       struct gtls_shared_creds **pcreds);
```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_gtls_shared_creds_free`

```
CURLcode Curl_gtls_shared_creds_up_ref(struct gtls_shared_creds *creds);
void Curl_gtls_shared_creds_free(struct gtls_shared_creds **pcreds);

```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_gtls_shared_creds_up_ref`

```
                                       struct gtls_shared_creds **pcreds);
CURLcode Curl_gtls_shared_creds_up_ref(struct gtls_shared_creds *creds);
vo...
```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_gtls_verifyserver`

```

CURLcode Curl_gtls_verifyserver(struct Curl_easy *data,
                                gnutls_session_t session,
```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_ssl`

```

extern const struct Curl_ssl Curl_ssl_gnutls;

```

[↑ Back to docs](gtls_h_docs.md)

### `Curl_ssl_gnutls`

```

extern const struct Curl_ssl Curl_ssl_gnutls;

```

[↑ Back to docs](gtls_h_docs.md)

### `cb_setup`

```
                            const unsigned char *alpn, size_t alpn_len,
                            Curl_gtls_ctx_setup_cb *cb_setup,
                ...
```

[↑ Back to docs](gtls_h_docs.md)

### `cb_user_data`

```
                            Curl_gtls_ctx_setup_cb *cb_setup,
                            void *cb_user_data,
                            void *ssl_us...
```

[↑ Back to docs](gtls_h_docs.md)

### `cfilter`

```
struct Curl_easy;
struct Curl_cfilter;
struct ssl_primary_config;
```

[↑ Back to docs](gtls_h_docs.md)

### `char`

```
  gnutls_certificate_credentials_t creds;
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared cre...
```

[↑ Back to docs](gtls_h_docs.md)

### `config`

```
struct Curl_cfilter;
struct ssl_primary_config;
struct ssl_config_data;
```

[↑ Back to docs](gtls_h_docs.md)

### `const`

```
                            struct ssl_peer *peer,
                            const unsigned char *alpn, size_t alpn_len,
                           ...
```

[↑ Back to docs](gtls_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gtls_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `created`

```
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared creds was created */
  size_t refcount;
```

[↑ Back to docs](gtls_h_docs.md)

### `creds`

```

struct gtls_shared_creds {
  gnutls_certificate_credentials_t creds;
```

[↑ Back to docs](gtls_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include <curl/curl.h>
```

[↑ Back to docs](gtls_h_docs.md)

### `curltime`

```
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared creds was created */
  size_t refcount;
```

[↑ Back to docs](gtls_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `data`

```
struct ssl_primary_config;
struct ssl_config_data;
struct ssl_peer;
```

[↑ Back to docs](gtls_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_GTLS_H
#define HEADER_CURL_GTLS_H
/***************************************************************************
```

[↑ Back to docs](gtls_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_h_docs.md)

### `disabled`

```
#ifdef USE_TLS_SRP
/* the functionality is not disabled */
#define USE_GNUTLS_SRP
```

[↑ Back to docs](gtls_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gtls_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_h_docs.md)


## E

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `endif`

```
#define USE_GNUTLS_SRP
#endif
#endif
```

[↑ Back to docs](gtls_h_docs.md)

### `exists`

```
#ifdef HAVE_GNUTLS_SRP
/* the function exists */
#ifdef USE_TLS_SRP
```

[↑ Back to docs](gtls_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `extern`

```

extern const struct Curl_ssl Curl_ssl_gnutls;

```

[↑ Back to docs](gtls_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_h_docs.md)

### `function`

```
#ifdef HAVE_GNUTLS_SRP
/* the function exists */
#ifdef USE_TLS_SRP
```

[↑ Back to docs](gtls_h_docs.md)

### `functionality`

```
#ifdef USE_TLS_SRP
/* the functionality is not disabled */
#define USE_GNUTLS_SRP
```

[↑ Back to docs](gtls_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](gtls_h_docs.md)


## G

### `gctx`

```

CURLcode Curl_gtls_ctx_init(struct gtls_ctx *gctx,
                            struct Curl_cfilter *cf,
```

[↑ Back to docs](gtls_h_docs.md)

### `generate`

```
  gnutls_certificate_credentials_t creds;
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared cre...
```

[↑ Back to docs](gtls_h_docs.md)

### `gnutls`

```

#include <gnutls/gnutls.h>
#include "timeval.h"
```

[↑ Back to docs](gtls_h_docs.md)

### `gnutls_certificate_credentials_t`

```
struct gtls_shared_creds {
  gnutls_certificate_credentials_t creds;
  char *CAfile; /* CAfile path used to generate X509 store */
```

[↑ Back to docs](gtls_h_docs.md)

### `gnutls_session_t`

```
struct gtls_ctx {
  gnutls_session_t session;
  struct gtls_shared_creds *shared_creds;
```

[↑ Back to docs](gtls_h_docs.md)

### `gnutls_srp_client_credentials_t`

```
#ifdef USE_GNUTLS_SRP
  gnutls_srp_client_credentials_t srp_client_cred;
#endif
```

[↑ Back to docs](gtls_h_docs.md)

### `gtls`

```

struct gtls_shared_creds {
  gnutls_certificate_credentials_t creds;
```

[↑ Back to docs](gtls_h_docs.md)

### `gtls_ctx`

```

struct gtls_ctx {
  gnutls_session_t session;
```

[↑ Back to docs](gtls_h_docs.md)

### `gtls_shared_creds`

```

struct gtls_shared_creds {
  gnutls_certificate_credentials_t creds;
```

[↑ Back to docs](gtls_h_docs.md)


## H

### `HAVE_GNUTLS_SRP`

```

#ifdef HAVE_GNUTLS_SRP
/* the function exists */
```

[↑ Back to docs](gtls_h_docs.md)

### `HEADER_CURL_GTLS_H`

```
#ifndef HEADER_CURL_GTLS_H
#define HEADER_CURL_GTLS_H
```

[↑ Back to docs](gtls_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](gtls_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `ifdef`

```

#ifdef USE_GNUTLS

```

[↑ Back to docs](gtls_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_GTLS_H
#define HEADER_CURL_GTLS_H
```

[↑ Back to docs](gtls_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `include`

```

#include "curl_setup.h"
#include <curl/curl.h>
```

[↑ Back to docs](gtls_h_docs.md)

### `io_result`

```
#endif
  CURLcode io_result; /* result of last IO cfilter operation */
  BIT(sent_shutdown);
```

[↑ Back to docs](gtls_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](gtls_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `last`

```
#endif
  CURLcode io_result; /* result of last IO cfilter operation */
  BIT(sent_shutdown);
```

[↑ Back to docs](gtls_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_h_docs.md)


## N

### `not`

```
#ifdef USE_TLS_SRP
/* the functionality is not disabled */
#define USE_GNUTLS_SRP
```

[↑ Back to docs](gtls_h_docs.md)


## O

### `operation`

```
#endif
  CURLcode io_result; /* result of last IO cfilter operation */
  BIT(sent_shutdown);
```

[↑ Back to docs](gtls_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](gtls_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_h_docs.md)

### `path`

```
  gnutls_certificate_credentials_t creds;
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared cre...
```

[↑ Back to docs](gtls_h_docs.md)

### `pcreds`

```
CURLcode Curl_gtls_shared_creds_create(struct Curl_easy *data,
                                       struct gtls_shared_creds **pcreds);
CURLcode Cur...
```

[↑ Back to docs](gtls_h_docs.md)

### `peer`

```
struct ssl_config_data;
struct ssl_peer;

```

[↑ Back to docs](gtls_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gtls_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gtls_h_docs.md)

### `pinned_key`

```
                                struct ssl_peer *peer,
                                const char *pinned_key);

```

[↑ Back to docs](gtls_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_h_docs.md)

### `refcount`

```
  struct curltime time; /* when the shared creds was created */
  size_t refcount;
  BIT(trust_setup); /* x509 anchors + CRLs have been set up */
```

[↑ Back to docs](gtls_h_docs.md)

### `result`

```
#endif
  CURLcode io_result; /* result of last IO cfilter operation */
  BIT(sent_shutdown);
```

[↑ Back to docs](gtls_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gtls_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_h_docs.md)

### `sent_shutdown`

```
  CURLcode io_result; /* result of last IO cfilter operation */
  BIT(sent_shutdown);
};
```

[↑ Back to docs](gtls_h_docs.md)

### `session`

```
struct gtls_ctx {
  gnutls_session_t session;
  struct gtls_shared_creds *shared_creds;
```

[↑ Back to docs](gtls_h_docs.md)

### `set`

```

#include "curl_setup.h"
#include <curl/curl.h>
```

[↑ Back to docs](gtls_h_docs.md)

### `shared`

```

struct gtls_shared_creds {
  gnutls_certificate_credentials_t creds;
```

[↑ Back to docs](gtls_h_docs.md)

### `shared_creds`

```

struct gtls_shared_creds {
  gnutls_certificate_credentials_t creds;
```

[↑ Back to docs](gtls_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_h_docs.md)

### `size_t`

```
  struct curltime time; /* when the shared creds was created */
  size_t refcount;
  BIT(trust_setup); /* x509 anchors + CRLs have been set up */
```

[↑ Back to docs](gtls_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_h_docs.md)

### `srp_client_cred`

```
#ifdef USE_GNUTLS_SRP
  gnutls_srp_client_credentials_t srp_client_cred;
#endif
```

[↑ Back to docs](gtls_h_docs.md)

### `ssl_config`

```
struct ssl_primary_config;
struct ssl_config_data;
struct ssl_peer;
```

[↑ Back to docs](gtls_h_docs.md)

### `ssl_config_data`

```
struct ssl_primary_config;
struct ssl_config_data;
struct ssl_peer;
```

[↑ Back to docs](gtls_h_docs.md)

### `ssl_peer`

```
struct ssl_config_data;
struct ssl_peer;

```

[↑ Back to docs](gtls_h_docs.md)

### `ssl_primary_config`

```
struct Curl_cfilter;
struct ssl_primary_config;
struct ssl_config_data;
```

[↑ Back to docs](gtls_h_docs.md)

### `ssl_user_data`

```
                            void *cb_user_data,
                            void *ssl_user_data);

```

[↑ Back to docs](gtls_h_docs.md)

### `store`

```
  gnutls_certificate_credentials_t creds;
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared cre...
```

[↑ Back to docs](gtls_h_docs.md)

### `struct`

```

struct Curl_easy;
struct Curl_cfilter;
```

[↑ Back to docs](gtls_h_docs.md)


## T

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_h_docs.md)

### `time`

```
#include <gnutls/gnutls.h>
#include "timeval.h"

```

[↑ Back to docs](gtls_h_docs.md)

### `timeval`

```
#include <gnutls/gnutls.h>
#include "timeval.h"

```

[↑ Back to docs](gtls_h_docs.md)

### `trust_setup`

```
  size_t refcount;
  BIT(trust_setup); /* x509 anchors + CRLs have been set up */
};
```

[↑ Back to docs](gtls_h_docs.md)

### `typedef`

```

typedef CURLcode Curl_gtls_ctx_setup_cb(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
```

[↑ Back to docs](gtls_h_docs.md)


## U

### `USE_GNUTLS`

```

#ifdef USE_GNUTLS

```

[↑ Back to docs](gtls_h_docs.md)

### `USE_GNUTLS_SRP`

```
/* the functionality is not disabled */
#define USE_GNUTLS_SRP
#endif
```

[↑ Back to docs](gtls_h_docs.md)

### `USE_TLS_SRP`

```
/* the function exists */
#ifdef USE_TLS_SRP
/* the functionality is not disabled */
```

[↑ Back to docs](gtls_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](gtls_h_docs.md)

### `unsigned`

```
                            struct ssl_peer *peer,
                            const unsigned char *alpn, size_t alpn_len,
                           ...
```

[↑ Back to docs](gtls_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_h_docs.md)

### `used`

```
  gnutls_certificate_credentials_t creds;
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared cre...
```

[↑ Back to docs](gtls_h_docs.md)

### `user_data`

```
                                        struct Curl_easy *data,
                                        void *user_data);

```

[↑ Back to docs](gtls_h_docs.md)


## V

### `void`

```
CURLcode Curl_gtls_shared_creds_up_ref(struct gtls_shared_creds *creds);
void Curl_gtls_shared_creds_free(struct gtls_shared_creds **pcreds);

```

[↑ Back to docs](gtls_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gtls_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](gtls_h_docs.md)

### `was`

```
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared creds was created */
  size_t refcount;
```

[↑ Back to docs](gtls_h_docs.md)

### `when`

```
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared creds was created */
  size_t refcount;
```

[↑ Back to docs](gtls_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](gtls_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](gtls_h_docs.md)


## X

### `X509`

```
  gnutls_certificate_credentials_t creds;
  char *CAfile; /* CAfile path used to generate X509 store */
  struct curltime time; /* when the shared cre...
```

[↑ Back to docs](gtls_h_docs.md)

### `x509`

```
  size_t refcount;
  BIT(trust_setup); /* x509 anchors + CRLs have been set up */
};
```

[↑ Back to docs](gtls_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](gtls_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](gtls_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
