# Keywords Index: vquic-tls.h

**Source:** `third_party/curl/lib/vquic/vquic-tls.h`
**Total Keywords:** 173

---


## A

### `ALPN`

```
 * @param peer        the peer that will be connected to
 * @param alpn        the ALPN string in protocol format ((len+bytes+)+),
 *                 ...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `After`

```
/**
 * After the QUIC basic handshake has been, verify that the peer
 * (and its certificate) fulfill our requirements.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `all`

```
/**
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `alpn`

```
 * @param peer        the peer that will be connected to
 * @param alpn        the ALPN string in protocol format ((len+bytes+)+),
 *                 ...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `alpn_len`

```
 *                    may be NULL
 * @param alpn_len    the overall number of bytes in `alpn`
 * @param cb_setup    optional callback for very early T...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `application`

```
 ± @param cb_user_data user_data param for callback
 * @param ssl_user_data  optional pointer to set in TLS application context
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)


## B

### `backend`

```
 * do early initializations on the not otherwise configured TLS
 * instances created. This varies by TLS backend:
 * - openssl/wolfssl: SSL_CTX* has j...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `based`

```
/**
 * Initialize the QUIC TLS instances based of the SSL configurations
 * for the connection filter, transfer and peer.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `basic`

```
/**
 * After the QUIC basic handshake has been, verify that the peer
 * (and its certificate) fulfill our requirements.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `been`

```
 * instances created. This varies by TLS backend:
 * - openssl/wolfssl: SSL_CTX* has just been created
 * - gnutls: gtls_client_init() has run
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `bufq`

```
#include "curl_setup.h"
#include "bufq.h"
#include "vtls/openssl.h"
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `bytes`

```
 * @param peer        the peer that will be connected to
 * @param alpn        the ALPN string in protocol format ((len+bytes+)+),
 *                 ...
```

[↑ Back to docs](vquic-tls_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `CURLcode`

```
 */
typedef CURLcode Curl_vquic_tls_ctx_setup(struct Curl_cfilter *cf,
                                          struct Curl_easy *data,
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Callback`

```
/**
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Cleanup`

```
/**
 * Cleanup all data that has been initialized.
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Curl_cfilter`

```
 */
typedef CURLcode Curl_vquic_tls_ctx_setup(struct Curl_cfilter *cf,
                                          struct Curl_easy *data,
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Curl_easy`

```
typedef CURLcode Curl_vquic_tls_ctx_setup(struct Curl_cfilter *cf,
                                          struct Curl_easy *data,
                 ...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Curl_vquic_tls_before_recv`

```

CURLcode Curl_vquic_tls_before_recv(struct curl_tls_ctx *ctx,
                                    struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Curl_vquic_tls_cleanup`

```
 */
void Curl_vquic_tls_cleanup(struct curl_tls_ctx *ctx);

```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Curl_vquic_tls_ctx_setup`

```
 */
typedef CURLcode Curl_vquic_tls_ctx_setup(struct Curl_cfilter *cf,
                                          struct Curl_easy *data,
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Curl_vquic_tls_init`

```
/**
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Curl_vquic_tls_verify_peer`

```
 */
CURLcode Curl_vquic_tls_verify_peer(struct curl_tls_ctx *ctx,
                                    struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `callback`

```
 * @param alpn_len    the overall number of bytes in `alpn`
 * @param cb_setup    optional callback for very early TLS config
 ± @param cb_user_data u...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `can`

```
/**
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `cb_setup`

```
 * @param alpn_len    the overall number of bytes in `alpn`
 * @param cb_setup    optional callback for very early TLS config
 ± @param cb_user_data u...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `cb_user_data`

```
                                          struct Curl_easy *data,
                                          void *cb_user_data);

```

[↑ Back to docs](vquic-tls_h_docs.md)

### `certificate`

```
 * After the QUIC basic handshake has been, verify that the peer
 * (and its certificate) fulfill our requirements.
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `char`

```
                             struct ssl_peer *peer,
                             const char *alpn, size_t alpn_len,
                             Curl_...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `config`

```
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
 * instances created. This vari...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `configurations`

```
/**
 * Initialize the QUIC TLS instances based of the SSL configurations
 * for the connection filter, transfer and peer.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `configured`

```
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
 * instances created. This vari...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `connected`

```
 * @param data        the transfer involved
 * @param peer        the peer that will be connected to
 * @param alpn        the ALPN string in protocol...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `connection`

```
 * Initialize the QUIC TLS instances based of the SSL configurations
 * for the connection filter, transfer and peer.
 * @param ctx         the TLS co...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `const`

```
                             struct ssl_peer *peer,
                             const char *alpn, size_t alpn_len,
                             Curl_...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `context`

```
 * for the connection filter, transfer and peer.
 * @param ctx         the TLS context to initialize
 * @param cf          the connection filter invol...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `created`

```
 * do early initializations on the not otherwise configured TLS
 * instances created. This varies by TLS backend:
 * - openssl/wolfssl: SSL_CTX* has j...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `ctx`

```

struct curl_tls_ctx {
#ifdef USE_OPENSSL
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"
#include "bufq.h"
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `curl_tls_ctx`

```

struct curl_tls_ctx {
#ifdef USE_OPENSSL
```

[↑ Back to docs](vquic-tls_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `data`

```
typedef CURLcode Curl_vquic_tls_ctx_setup(struct Curl_cfilter *cf,
                                          struct Curl_easy *data,
                 ...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_VQUIC_TLS_H
#define HEADER_CURL_VQUIC_TLS_H
/***************************************************************************
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `defined`

```

#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)


## E

### `early`

```
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
 * instances created. This vari...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `elif`

```
  struct ossl_ctx ossl;
#elif defined(USE_GNUTLS)
  struct gtls_ctx gtls;
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `endif`

```
  struct wolfssl_ctx wssl;
#endif
};
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)


## F

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `filter`

```
 */
typedef CURLcode Curl_vquic_tls_ctx_setup(struct Curl_cfilter *cf,
                                          struct Curl_easy *data,
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `for`

```
 * Initialize the QUIC TLS instances based of the SSL configurations
 * for the connection filter, transfer and peer.
 * @param ctx         the TLS co...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `format`

```
 * @param peer        the peer that will be connected to
 * @param alpn        the ALPN string in protocol format ((len+bytes+)+),
 *                 ...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `fulfill`

```
 * After the QUIC basic handshake has been, verify that the peer
 * (and its certificate) fulfill our requirements.
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)


## G

### `gnutls`

```
 * - openssl/wolfssl: SSL_CTX* has just been created
 * - gnutls: gtls_client_init() has run
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `gtls`

```
#elif defined(USE_GNUTLS)
  struct gtls_ctx gtls;
#elif defined(USE_WOLFSSL)
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `gtls_client_init`

```
 * - openssl/wolfssl: SSL_CTX* has just been created
 * - gnutls: gtls_client_init() has run
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `gtls_ctx`

```
#elif defined(USE_GNUTLS)
  struct gtls_ctx gtls;
#elif defined(USE_WOLFSSL)
```

[↑ Back to docs](vquic-tls_h_docs.md)


## H

### `HEADER_CURL_VQUIC_TLS_H`

```
#ifndef HEADER_CURL_VQUIC_TLS_H
#define HEADER_CURL_VQUIC_TLS_H
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `handshake`

```
/**
 * After the QUIC basic handshake has been, verify that the peer
 * (and its certificate) fulfill our requirements.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `has`

```
 * instances created. This varies by TLS backend:
 * - openssl/wolfssl: SSL_CTX* has just been created
 * - gnutls: gtls_client_init() has run
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Initialize`

```
/**
 * Initialize the QUIC TLS instances based of the SSL configurations
 * for the connection filter, transfer and peer.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `ifdef`

```
struct curl_tls_ctx {
#ifdef USE_OPENSSL
  struct ossl_ctx ossl;
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_VQUIC_TLS_H
#define HEADER_CURL_VQUIC_TLS_H
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `include`

```

#include "curl_setup.h"
#include "bufq.h"
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `initializations`

```
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
 * instances created. This vari...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `initialize`

```
 * for the connection filter, transfer and peer.
 * @param ctx         the TLS context to initialize
 * @param cf          the connection filter invol...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `initialized`

```
/**
 * Cleanup all data that has been initialized.
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `instances`

```
 * do early initializations on the not otherwise configured TLS
 * instances created. This varies by TLS backend:
 * - openssl/wolfssl: SSL_CTX* has j...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `involved`

```
 * @param ctx         the TLS context to initialize
 * @param cf          the connection filter involved
 * @param data        the transfer involved
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `its`

```
 * After the QUIC basic handshake has been, verify that the peer
 * (and its certificate) fulfill our requirements.
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)


## J

### `just`

```
 * instances created. This varies by TLS backend:
 * - openssl/wolfssl: SSL_CTX* has just been created
 * - gnutls: gtls_client_init() has run
```

[↑ Back to docs](vquic-tls_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `len`

```
 * @param peer        the peer that will be connected to
 * @param alpn        the ALPN string in protocol format ((len+bytes+)+),
 *                 ...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_h_docs.md)


## N

### `NULL`

```
 * @param alpn        the ALPN string in protocol format ((len+bytes+)+),
 *                    may be NULL
 * @param alpn_len    the overall number o...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `not`

```
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
 * instances created. This vari...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `number`

```
 *                    may be NULL
 * @param alpn_len    the overall number of bytes in `alpn`
 * @param cb_setup    optional callback for very early T...
```

[↑ Back to docs](vquic-tls_h_docs.md)


## O

### `openssl`

```
#include "bufq.h"
#include "vtls/openssl.h"

```

[↑ Back to docs](vquic-tls_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `optional`

```
 * @param alpn_len    the overall number of bytes in `alpn`
 * @param cb_setup    optional callback for very early TLS config
 ± @param cb_user_data u...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `ossl`

```
#ifdef USE_OPENSSL
  struct ossl_ctx ossl;
#elif defined(USE_GNUTLS)
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `ossl_ctx`

```
#ifdef USE_OPENSSL
  struct ossl_ctx ossl;
#elif defined(USE_GNUTLS)
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `otherwise`

```
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
 * instances created. This vari...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `our`

```
 * After the QUIC basic handshake has been, verify that the peer
 * (and its certificate) fulfill our requirements.
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `overall`

```
 *                    may be NULL
 * @param alpn_len    the overall number of bytes in `alpn`
 * @param cb_setup    optional callback for very early T...
```

[↑ Back to docs](vquic-tls_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `param`

```
 * for the connection filter, transfer and peer.
 * @param ctx         the TLS context to initialize
 * @param cf          the connection filter invol...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `passed`

```
/**
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `peer`

```
 * Initialize the QUIC TLS instances based of the SSL configurations
 * for the connection filter, transfer and peer.
 * @param ctx         the TLS co...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `pointer`

```
 ± @param cb_user_data user_data param for callback
 * @param ssl_user_data  optional pointer to set in TLS application context
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `protocol`

```
 * @param peer        the peer that will be connected to
 * @param alpn        the ALPN string in protocol format ((len+bytes+)+),
 *                 ...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_h_docs.md)


## Q

### `QUIC`

```
#ifndef HEADER_CURL_VQUIC_TLS_H
#define HEADER_CURL_VQUIC_TLS_H
```

[↑ Back to docs](vquic-tls_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `requirements`

```
 * After the QUIC basic handshake has been, verify that the peer
 * (and its certificate) fulfill our requirements.
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `run`

```
 * - openssl/wolfssl: SSL_CTX* has just been created
 * - gnutls: gtls_client_init() has run
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `SSL`

```
#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))

```

[↑ Back to docs](vquic-tls_h_docs.md)

### `SSL_CTX`

```
 * instances created. This varies by TLS backend:
 * - openssl/wolfssl: SSL_CTX* has just been created
 * - gnutls: gtls_client_init() has run
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `set`

```

#include "curl_setup.h"
#include "bufq.h"
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `size_t`

```
                             struct ssl_peer *peer,
                             const char *alpn, size_t alpn_len,
                             Curl_...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `ssl_peer`

```
                             struct Curl_easy *data,
                             struct ssl_peer *peer,
                             const char *alpn...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `ssl_user_data`

```
 ± @param cb_user_data user_data param for callback
 * @param ssl_user_data  optional pointer to set in TLS application context
 */
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `string`

```
 * @param peer        the peer that will be connected to
 * @param alpn        the ALPN string in protocol format ((len+bytes+)+),
 *                 ...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `struct`

```

struct curl_tls_ctx {
#ifdef USE_OPENSSL
```

[↑ Back to docs](vquic-tls_h_docs.md)


## T

### `TLS`

```
#ifndef HEADER_CURL_VQUIC_TLS_H
#define HEADER_CURL_VQUIC_TLS_H
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `that`

```
/**
 * Callback passed to `Curl_vquic_tls_init()` that can
 * do early initializations on the not otherwise configured TLS
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `transfer`

```
 * Initialize the QUIC TLS instances based of the SSL configurations
 * for the connection filter, transfer and peer.
 * @param ctx         the TLS co...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `typedef`

```
 */
typedef CURLcode Curl_vquic_tls_ctx_setup(struct Curl_cfilter *cf,
                                          struct Curl_easy *data,
```

[↑ Back to docs](vquic-tls_h_docs.md)


## U

### `USE_GNUTLS`

```
#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))

```

[↑ Back to docs](vquic-tls_h_docs.md)

### `USE_HTTP3`

```

#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `USE_OPENSSL`

```
#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))

```

[↑ Back to docs](vquic-tls_h_docs.md)

### `USE_WOLFSSL`

```
#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))

```

[↑ Back to docs](vquic-tls_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `user_data`

```
                                          struct Curl_easy *data,
                                          void *cb_user_data);

```

[↑ Back to docs](vquic-tls_h_docs.md)


## V

### `varies`

```
 * do early initializations on the not otherwise configured TLS
 * instances created. This varies by TLS backend:
 * - openssl/wolfssl: SSL_CTX* has j...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `verify`

```
/**
 * After the QUIC basic handshake has been, verify that the peer
 * (and its certificate) fulfill our requirements.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `very`

```
 * @param alpn_len    the overall number of bytes in `alpn`
 * @param cb_setup    optional callback for very early TLS config
 ± @param cb_user_data u...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `void`

```
                                          struct Curl_easy *data,
                                          void *cb_user_data);

```

[↑ Back to docs](vquic-tls_h_docs.md)

### `vtls`

```
#include "bufq.h"
#include "vtls/openssl.h"

```

[↑ Back to docs](vquic-tls_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `will`

```
 * @param data        the transfer involved
 * @param peer        the peer that will be connected to
 * @param alpn        the ALPN string in protocol...
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `wolfssl`

```

#include "vtls/wolfssl.h"

```

[↑ Back to docs](vquic-tls_h_docs.md)

### `wolfssl_ctx`

```
#elif defined(USE_WOLFSSL)
  struct wolfssl_ctx wssl;
#endif
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `wssl`

```
#elif defined(USE_WOLFSSL)
  struct wolfssl_ctx wssl;
#endif
```

[↑ Back to docs](vquic-tls_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
