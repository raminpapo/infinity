# Keywords Index: openssl.h

**Source:** `third_party/curl/lib/vtls/openssl.h`
**Total Keywords:** 217

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openssl_h_docs.md)

### `Add`

```
/*
 * Add a new session to the cache. Takes ownership of the session.
 */
```

[↑ Back to docs](openssl_h_docs.md)

### `address`

```
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield because it is passed by address. */...
```

[↑ Back to docs](openssl_h_docs.md)

### `all`

```
 * Setup the OpenSSL X509_STORE in `ssl_ctx` for the cfilter `cf` and
 * easy handle `data`. Will allow reuse of a shared cache if suitable
 * and con...
```

[↑ Back to docs](openssl_h_docs.md)

### `allow`

```
 * Setup the OpenSSL X509_STORE in `ssl_ctx` for the cfilter `cf` and
 * easy handle `data`. Will allow reuse of a shared cache if suitable
 * and con...
```

[↑ Back to docs](openssl_h_docs.md)

### `alpn`

```
                            int transport, /* TCP or QUIC */
                            const unsigned char *alpn, size_t alpn_len,
                 ...
```

[↑ Back to docs](openssl_h_docs.md)

### `alpn_len`

```
                            int transport, /* TCP or QUIC */
                            const unsigned char *alpn, size_t alpn_len,
                 ...
```

[↑ Back to docs](openssl_h_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openssl_h_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openssl_h_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `avoid`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)


## B

### `BIO`

```
  X509*    server_cert;
  BIO_METHOD *bio_method;
  CURLcode io_result;       /* result of last BIO cfilter operation */
```

[↑ Back to docs](openssl_h_docs.md)

### `BIO_METHOD`

```
  X509*    server_cert;
  BIO_METHOD *bio_method;
  CURLcode io_result;       /* result of last BIO cfilter operation */
```

[↑ Back to docs](openssl_h_docs.md)

### `BIT`

```
#endif
  BIT(x509_store_setup);            /* x509 store has been set up */
  BIT(reused_session);              /* session-ID was reused for this */
```

[↑ Back to docs](openssl_h_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openssl_h_docs.md)

### `because`

```
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield because it is passed by address. */...
```

[↑ Back to docs](openssl_h_docs.md)

### `been`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)

### `bio_method`

```
  X509*    server_cert;
  BIO_METHOD *bio_method;
  CURLcode io_result;       /* result of last BIO cfilter operation */
```

[↑ Back to docs](openssl_h_docs.md)

### `bitfield`

```
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield because it is passed by address. */...
```

[↑ Back to docs](openssl_h_docs.md)

### `bool`

```
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield because it is passed by address. */...
```

[↑ Back to docs](openssl_h_docs.md)


## C

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openssl_h_docs.md)

### `CURLcode`

```
  BIO_METHOD *bio_method;
  CURLcode io_result;       /* result of last BIO cfilter operation */
#ifndef HAVE_KEYLOG_CALLBACK
```

[↑ Back to docs](openssl_h_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl`

```

/* Struct to hold a Curl OpenSSL instance */
struct ossl_ctx {
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_cfilter`

```

typedef CURLcode Curl_ossl_ctx_setup_cb(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_easy`

```
typedef CURLcode Curl_ossl_ctx_setup_cb(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
                     ...
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_oss_check_peer_cert`

```
 */
CURLcode Curl_oss_check_peer_cert(struct Curl_cfilter *cf,
                                  struct Curl_easy *data,
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ossl_add_session`

```
 */
CURLcode Curl_ossl_add_session(struct Curl_cfilter *cf,
                               struct Curl_easy *data,
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ossl_certchain`

```

CURLcode Curl_ossl_certchain(struct Curl_easy *data, SSL *ssl);

```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ossl_ctx_configure`

```

CURLcode Curl_ossl_ctx_configure(struct Curl_cfilter *cf,
                                 struct Curl_easy *data,
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ossl_ctx_init`

```

CURLcode Curl_ossl_ctx_init(struct ossl_ctx *octx,
                            struct Curl_cfilter *cf,
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ossl_ctx_setup_cb`

```

typedef CURLcode Curl_ossl_ctx_setup_cb(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ossl_new_session_cb`

```

typedef int Curl_ossl_new_session_cb(SSL *ssl, SSL_SESSION *ssl_sessionid);

```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ossl_set_client_cert`

```

CURLcode Curl_ossl_set_client_cert(struct Curl_easy *data,
                                   SSL_CTX *ctx, char *cert_file,
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ossl_verifyhost`

```

CURLcode Curl_ossl_verifyhost(struct Curl_easy *data, struct connectdata *conn,
                              struct ssl_peer *peer, X509 *server_cer...
```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ssl`

```
                              struct ssl_peer *peer, X509 *server_cert);
extern const struct Curl_ssl Curl_ssl_openssl;

```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ssl_openssl`

```
                              struct ssl_peer *peer, X509 *server_cert);
extern const struct Curl_ssl Curl_ssl_openssl;

```

[↑ Back to docs](openssl_h_docs.md)

### `Curl_ssl_setup_x509_store`

```
 */
CURLcode Curl_ssl_setup_x509_store(struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
```

[↑ Back to docs](openssl_h_docs.md)

### `cache`

```
 * Setup the OpenSSL X509_STORE in `ssl_ctx` for the cfilter `cf` and
 * easy handle `data`. Will allow reuse of a shared cache if suitable
 * and con...
```

[↑ Back to docs](openssl_h_docs.md)

### `call`

```
/*
 * Get the server cert, verify it and show it, etc., only call failf() if
 * ssl config verifypeer or -host is set. Otherwise all this is for
```

[↑ Back to docs](openssl_h_docs.md)

### `cb_new_session`

```
                            void *cb_user_data,
                            Curl_ossl_new_session_cb *cb_new_session,
                            void...
```

[↑ Back to docs](openssl_h_docs.md)

### `cb_setup`

```
                            const unsigned char *alpn, size_t alpn_len,
                            Curl_ossl_ctx_setup_cb *cb_setup,
                ...
```

[↑ Back to docs](openssl_h_docs.md)

### `cb_user_data`

```
                            Curl_ossl_ctx_setup_cb *cb_setup,
                            void *cb_user_data,
                            Curl_ossl_ne...
```

[↑ Back to docs](openssl_h_docs.md)

### `cert`

```
  SSL*     ssl;
  X509*    server_cert;
  BIO_METHOD *bio_method;
```

[↑ Back to docs](openssl_h_docs.md)

### `cert_blob`

```
                                   SSL_CTX *ctx, char *cert_file,
                                   const struct curl_blob *cert_blob,
              ...
```

[↑ Back to docs](openssl_h_docs.md)

### `cert_file`

```
CURLcode Curl_ossl_set_client_cert(struct Curl_easy *data,
                                   SSL_CTX *ctx, char *cert_file,
                         ...
```

[↑ Back to docs](openssl_h_docs.md)

### `cert_type`

```
                                   const struct curl_blob *cert_blob,
                                   const char *cert_type, char *key_file,
      ...
```

[↑ Back to docs](openssl_h_docs.md)

### `cfilter`

```
  BIO_METHOD *bio_method;
  CURLcode io_result;       /* result of last BIO cfilter operation */
#ifndef HAVE_KEYLOG_CALLBACK
```

[↑ Back to docs](openssl_h_docs.md)

### `char`

```
                            int transport, /* TCP or QUIC */
                            const unsigned char *alpn, size_t alpn_len,
                 ...
```

[↑ Back to docs](openssl_h_docs.md)

### `config`

```
 * easy handle `data`. Will allow reuse of a shared cache if suitable
 * and configured.
 */
```

[↑ Back to docs](openssl_h_docs.md)

### `configured`

```
 * easy handle `data`. Will allow reuse of a shared cache if suitable
 * and configured.
 */
```

[↑ Back to docs](openssl_h_docs.md)

### `conn`

```

CURLcode Curl_ossl_verifyhost(struct Curl_easy *data, struct connectdata *conn,
                              struct ssl_peer *peer, X509 *server_cer...
```

[↑ Back to docs](openssl_h_docs.md)

### `connectdata`

```

CURLcode Curl_ossl_verifyhost(struct Curl_easy *data, struct connectdata *conn,
                              struct ssl_peer *peer, X509 *server_cer...
```

[↑ Back to docs](openssl_h_docs.md)

### `const`

```
                            int transport, /* TCP or QUIC */
                            const unsigned char *alpn, size_t alpn_len,
                 ...
```

[↑ Back to docs](openssl_h_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](openssl_h_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `created`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)

### `ctx`

```
/* Struct to hold a Curl OpenSSL instance */
struct ossl_ctx {
  /* these ones requires specific SSL-types */
```

[↑ Back to docs](openssl_h_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `curl_blob`

```
                                   SSL_CTX *ctx, char *cert_file,
                                   const struct curl_blob *cert_blob,
              ...
```

[↑ Back to docs](openssl_h_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](openssl_h_docs.md)


## D

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `data`

```

#include "urldata.h"

```

[↑ Back to docs](openssl_h_docs.md)

### `define`

```
#ifndef HEADER_CURL_SSLUSE_H
#define HEADER_CURL_SSLUSE_H
/***************************************************************************
```

[↑ Back to docs](openssl_h_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openssl_h_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openssl_h_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openssl_h_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openssl_h_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `dupes`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)


## E

### `easy`

```
typedef CURLcode Curl_ossl_ctx_setup_cb(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
                     ...
```

[↑ Back to docs](openssl_h_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `endif`

```
  bool keylog_done;
#endif
  BIT(x509_store_setup);            /* x509 store has been set up */
```

[↑ Back to docs](openssl_h_docs.md)

### `entry`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)

### `etc`

```
/*
 * Get the server cert, verify it and show it, etc., only call failf() if
 * ssl config verifypeer or -host is set. Otherwise all this is for
```

[↑ Back to docs](openssl_h_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `extern`

```
                              struct ssl_peer *peer, X509 *server_cert);
extern const struct Curl_ssl Curl_ssl_openssl;

```

[↑ Back to docs](openssl_h_docs.md)


## F

### `failf`

```
/*
 * Get the server cert, verify it and show it, etc., only call failf() if
 * ssl config verifypeer or -host is set. Otherwise all this is for
```

[↑ Back to docs](openssl_h_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openssl_h_docs.md)

### `for`

```
  BIT(x509_store_setup);            /* x509 store has been set up */
  BIT(reused_session);              /* session-ID was reused for this */
};
```

[↑ Back to docs](openssl_h_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](openssl_h_docs.md)


## G

### `Get`

```
/*
 * Get the server cert, verify it and show it, etc., only call failf() if
 * ssl config verifypeer or -host is set. Otherwise all this is for
```

[↑ Back to docs](openssl_h_docs.md)

### `get`

```
/*
 * This header should only be needed to get included by vtls.c, openssl.c
 * and ngtcp2.c
```

[↑ Back to docs](openssl_h_docs.md)


## H

### `HAVE_KEYLOG_CALLBACK`

```
  CURLcode io_result;       /* result of last BIO cfilter operation */
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has bee...
```

[↑ Back to docs](openssl_h_docs.md)

### `HEADER_CURL_SSLUSE_H`

```
#ifndef HEADER_CURL_SSLUSE_H
#define HEADER_CURL_SSLUSE_H
```

[↑ Back to docs](openssl_h_docs.md)

### `handle`

```
 * Setup the OpenSSL X509_STORE in `ssl_ctx` for the cfilter `cf` and
 * easy handle `data`. Will allow reuse of a shared cache if suitable
 * and con...
```

[↑ Back to docs](openssl_h_docs.md)

### `has`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openssl_h_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `header`

```
/*
 * This header should only be needed to get included by vtls.c, openssl.c
 * and ngtcp2.c
```

[↑ Back to docs](openssl_h_docs.md)

### `hold`

```

/* Struct to hold a Curl OpenSSL instance */
struct ossl_ctx {
```

[↑ Back to docs](openssl_h_docs.md)

### `host`

```

CURLcode Curl_ossl_verifyhost(struct Curl_easy *data, struct connectdata *conn,
                              struct ssl_peer *peer, X509 *server_cer...
```

[↑ Back to docs](openssl_h_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](openssl_h_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `ifdef`

```

#ifdef USE_OPENSSL
/*
```

[↑ Back to docs](openssl_h_docs.md)

### `ifndef`

```
#ifndef HEADER_CURL_SSLUSE_H
#define HEADER_CURL_SSLUSE_H
```

[↑ Back to docs](openssl_h_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](openssl_h_docs.md)

### `included`

```
/*
 * This header should only be needed to get included by vtls.c, openssl.c
 * and ngtcp2.c
```

[↑ Back to docs](openssl_h_docs.md)

### `informational`

```
 * ssl config verifypeer or -host is set. Otherwise all this is for
 * informational purposes only!
 */
```

[↑ Back to docs](openssl_h_docs.md)

### `instance`

```

/* Struct to hold a Curl OpenSSL instance */
struct ossl_ctx {
```

[↑ Back to docs](openssl_h_docs.md)

### `int`

```

typedef int Curl_ossl_new_session_cb(SSL *ssl, SSL_SESSION *ssl_sessionid);

```

[↑ Back to docs](openssl_h_docs.md)

### `io_result`

```
  BIO_METHOD *bio_method;
  CURLcode io_result;       /* result of last BIO cfilter operation */
#ifndef HAVE_KEYLOG_CALLBACK
```

[↑ Back to docs](openssl_h_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `key_blob`

```
                                   const char *cert_type, char *key_file,
                                   const struct curl_blob *key_blob,
       ...
```

[↑ Back to docs](openssl_h_docs.md)

### `key_file`

```
                                   const struct curl_blob *cert_blob,
                                   const char *cert_type, char *key_file,
      ...
```

[↑ Back to docs](openssl_h_docs.md)

### `key_passwd`

```
                                   const struct curl_blob *key_blob,
                                   const char *key_type, char *key_passwd);

```

[↑ Back to docs](openssl_h_docs.md)

### `key_type`

```
                                   const struct curl_blob *key_blob,
                                   const char *key_type, char *key_passwd);

```

[↑ Back to docs](openssl_h_docs.md)

### `keylog`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)

### `keylog_done`

```
     This is a bool and not a bitfield because it is passed by address. */
  bool keylog_done;
#endif
```

[↑ Back to docs](openssl_h_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `last`

```
  BIO_METHOD *bio_method;
  CURLcode io_result;       /* result of last BIO cfilter operation */
#ifndef HAVE_KEYLOG_CALLBACK
```

[↑ Back to docs](openssl_h_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openssl_h_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openssl_h_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openssl_h_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openssl_h_docs.md)


## N

### `needed`

```
/*
 * This header should only be needed to get included by vtls.c, openssl.c
 * and ngtcp2.c
```

[↑ Back to docs](openssl_h_docs.md)

### `new`

```

typedef int Curl_ossl_new_session_cb(SSL *ssl, SSL_SESSION *ssl_sessionid);

```

[↑ Back to docs](openssl_h_docs.md)

### `ngtcp2`

```
 * This header should only be needed to get included by vtls.c, openssl.c
 * and ngtcp2.c
 */
```

[↑ Back to docs](openssl_h_docs.md)

### `not`

```
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield because it is passed by address. */...
```

[↑ Back to docs](openssl_h_docs.md)


## O

### `OPENSSL_VERSION_NUMBER`

```

#if (OPENSSL_VERSION_NUMBER < 0x30000000L)
#define SSL_get1_peer_certificate SSL_get_peer_certificate
```

[↑ Back to docs](openssl_h_docs.md)

### `OpenSSL`

```

/* Struct to hold a Curl OpenSSL instance */
struct ossl_ctx {
```

[↑ Back to docs](openssl_h_docs.md)

### `Otherwise`

```
 * Get the server cert, verify it and show it, etc., only call failf() if
 * ssl config verifypeer or -host is set. Otherwise all this is for
 * infor...
```

[↑ Back to docs](openssl_h_docs.md)

### `octx`

```

CURLcode Curl_ossl_ctx_init(struct ossl_ctx *octx,
                            struct Curl_cfilter *cf,
```

[↑ Back to docs](openssl_h_docs.md)

### `once`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)

### `ones`

```
struct ossl_ctx {
  /* these ones requires specific SSL-types */
  SSL_CTX* ssl_ctx;
```

[↑ Back to docs](openssl_h_docs.md)

### `only`

```
/*
 * This header should only be needed to get included by vtls.c, openssl.c
 * and ngtcp2.c
```

[↑ Back to docs](openssl_h_docs.md)

### `openssl`

```
/*
 * This header should only be needed to get included by vtls.c, openssl.c
 * and ngtcp2.c
```

[↑ Back to docs](openssl_h_docs.md)

### `operation`

```
  BIO_METHOD *bio_method;
  CURLcode io_result;       /* result of last BIO cfilter operation */
#ifndef HAVE_KEYLOG_CALLBACK
```

[↑ Back to docs](openssl_h_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openssl_h_docs.md)

### `ossl_ctx`

```
/* Struct to hold a Curl OpenSSL instance */
struct ossl_ctx {
  /* these ones requires specific SSL-types */
```

[↑ Back to docs](openssl_h_docs.md)

### `ossl_typ`

```
 */
#include <openssl/ossl_typ.h>
#include <openssl/ssl.h>
```

[↑ Back to docs](openssl_h_docs.md)

### `ownership`

```
/*
 * Add a new session to the cache. Takes ownership of the session.
 */
```

[↑ Back to docs](openssl_h_docs.md)


## P

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](openssl_h_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openssl_h_docs.md)

### `passed`

```
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield because it is passed by address. */...
```

[↑ Back to docs](openssl_h_docs.md)

### `peer`

```
                            struct Curl_easy *data,
                            struct ssl_peer *peer,
                            int transport, /* T...
```

[↑ Back to docs](openssl_h_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](openssl_h_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](openssl_h_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openssl_h_docs.md)

### `purposes`

```
 * ssl config verifypeer or -host is set. Otherwise all this is for
 * informational purposes only!
 */
```

[↑ Back to docs](openssl_h_docs.md)


## Q

### `QUIC`

```
                            struct ssl_peer *peer,
                            int transport, /* TCP or QUIC */
                            const unsi...
```

[↑ Back to docs](openssl_h_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openssl_h_docs.md)

### `requires`

```
struct ossl_ctx {
  /* these ones requires specific SSL-types */
  SSL_CTX* ssl_ctx;
```

[↑ Back to docs](openssl_h_docs.md)

### `result`

```
  BIO_METHOD *bio_method;
  CURLcode io_result;       /* result of last BIO cfilter operation */
#ifndef HAVE_KEYLOG_CALLBACK
```

[↑ Back to docs](openssl_h_docs.md)

### `reuse`

```
  BIT(x509_store_setup);            /* x509 store has been set up */
  BIT(reused_session);              /* session-ID was reused for this */
};
```

[↑ Back to docs](openssl_h_docs.md)

### `reused`

```
  BIT(x509_store_setup);            /* x509 store has been set up */
  BIT(reused_session);              /* session-ID was reused for this */
};
```

[↑ Back to docs](openssl_h_docs.md)

### `reused_session`

```
  BIT(x509_store_setup);            /* x509 store has been set up */
  BIT(reused_session);              /* session-ID was reused for this */
};
```

[↑ Back to docs](openssl_h_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `SSL`

```
#ifndef HEADER_CURL_SSLUSE_H
#define HEADER_CURL_SSLUSE_H
```

[↑ Back to docs](openssl_h_docs.md)

### `SSL_CTX`

```
  /* these ones requires specific SSL-types */
  SSL_CTX* ssl_ctx;
  SSL*     ssl;
```

[↑ Back to docs](openssl_h_docs.md)

### `SSL_SESSION`

```

typedef int Curl_ossl_new_session_cb(SSL *ssl, SSL_SESSION *ssl_sessionid);

```

[↑ Back to docs](openssl_h_docs.md)

### `SSL_get1_peer_certificate`

```
#if (OPENSSL_VERSION_NUMBER < 0x30000000L)
#define SSL_get1_peer_certificate SSL_get_peer_certificate
#endif
```

[↑ Back to docs](openssl_h_docs.md)

### `SSL_get_peer_certificate`

```
#if (OPENSSL_VERSION_NUMBER < 0x30000000L)
#define SSL_get1_peer_certificate SSL_get_peer_certificate
#endif
```

[↑ Back to docs](openssl_h_docs.md)

### `Set`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)

### `Setup`

```
/**
 * Setup the OpenSSL X509_STORE in `ssl_ctx` for the cfilter `cf` and
 * easy handle `data`. Will allow reuse of a shared cache if suitable
```

[↑ Back to docs](openssl_h_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](openssl_h_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `Struct`

```

/* Struct to hold a Curl OpenSSL instance */
struct ossl_ctx {
```

[↑ Back to docs](openssl_h_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openssl_h_docs.md)

### `server`

```
  SSL*     ssl;
  X509*    server_cert;
  BIO_METHOD *bio_method;
```

[↑ Back to docs](openssl_h_docs.md)

### `server_cert`

```
  SSL*     ssl;
  X509*    server_cert;
  BIO_METHOD *bio_method;
```

[↑ Back to docs](openssl_h_docs.md)

### `session`

```
  BIT(x509_store_setup);            /* x509 store has been set up */
  BIT(reused_session);              /* session-ID was reused for this */
};
```

[↑ Back to docs](openssl_h_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](openssl_h_docs.md)

### `shared`

```
 * Setup the OpenSSL X509_STORE in `ssl_ctx` for the cfilter `cf` and
 * easy handle `data`. Will allow reuse of a shared cache if suitable
 * and con...
```

[↑ Back to docs](openssl_h_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openssl_h_docs.md)

### `show`

```
/*
 * Get the server cert, verify it and show it, etc., only call failf() if
 * ssl config verifypeer or -host is set. Otherwise all this is for
```

[↑ Back to docs](openssl_h_docs.md)

### `size_t`

```
                            int transport, /* TCP or QUIC */
                            const unsigned char *alpn, size_t alpn_len,
                 ...
```

[↑ Back to docs](openssl_h_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openssl_h_docs.md)

### `specific`

```
struct ossl_ctx {
  /* these ones requires specific SSL-types */
  SSL_CTX* ssl_ctx;
```

[↑ Back to docs](openssl_h_docs.md)

### `ssl`

```
/*
 * This header should only be needed to get included by vtls.c, openssl.c
 * and ngtcp2.c
```

[↑ Back to docs](openssl_h_docs.md)

### `ssl_ctx`

```
/* Struct to hold a Curl OpenSSL instance */
struct ossl_ctx {
  /* these ones requires specific SSL-types */
```

[↑ Back to docs](openssl_h_docs.md)

### `ssl_peer`

```
                            struct Curl_easy *data,
                            struct ssl_peer *peer,
                            int transport, /* T...
```

[↑ Back to docs](openssl_h_docs.md)

### `ssl_sessionid`

```

typedef int Curl_ossl_new_session_cb(SSL *ssl, SSL_SESSION *ssl_sessionid);

```

[↑ Back to docs](openssl_h_docs.md)

### `ssl_user_data`

```
                            Curl_ossl_new_session_cb *cb_new_session,
                            void *ssl_user_data);

```

[↑ Back to docs](openssl_h_docs.md)

### `store`

```
#endif
  BIT(x509_store_setup);            /* x509 store has been set up */
  BIT(reused_session);              /* session-ID was reused for this */
```

[↑ Back to docs](openssl_h_docs.md)

### `struct`

```
/* Struct to hold a Curl OpenSSL instance */
struct ossl_ctx {
  /* these ones requires specific SSL-types */
```

[↑ Back to docs](openssl_h_docs.md)

### `suitable`

```
 * Setup the OpenSSL X509_STORE in `ssl_ctx` for the cfilter `cf` and
 * easy handle `data`. Will allow reuse of a shared cache if suitable
 * and con...
```

[↑ Back to docs](openssl_h_docs.md)


## T

### `TCP`

```
                            struct ssl_peer *peer,
                            int transport, /* TCP or QUIC */
                            const unsi...
```

[↑ Back to docs](openssl_h_docs.md)

### `Takes`

```
/*
 * Add a new session to the cache. Takes ownership of the session.
 */
```

[↑ Back to docs](openssl_h_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openssl_h_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openssl_h_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openssl_h_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openssl_h_docs.md)

### `these`

```
struct ossl_ctx {
  /* these ones requires specific SSL-types */
  SSL_CTX* ssl_ctx;
```

[↑ Back to docs](openssl_h_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openssl_h_docs.md)

### `transport`

```
                            struct ssl_peer *peer,
                            int transport, /* TCP or QUIC */
                            const unsi...
```

[↑ Back to docs](openssl_h_docs.md)

### `true`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)

### `typedef`

```

typedef CURLcode Curl_ossl_ctx_setup_cb(struct Curl_cfilter *cf,
                                        struct Curl_easy *data,
```

[↑ Back to docs](openssl_h_docs.md)

### `types`

```
struct ossl_ctx {
  /* these ones requires specific SSL-types */
  SSL_CTX* ssl_ctx;
```

[↑ Back to docs](openssl_h_docs.md)


## U

### `USE_OPENSSL`

```

#ifdef USE_OPENSSL
/*
```

[↑ Back to docs](openssl_h_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](openssl_h_docs.md)

### `unsigned`

```
                            int transport, /* TCP or QUIC */
                            const unsigned char *alpn, size_t alpn_len,
                 ...
```

[↑ Back to docs](openssl_h_docs.md)

### `urldata`

```

#include "urldata.h"

```

[↑ Back to docs](openssl_h_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openssl_h_docs.md)

### `user_data`

```
                                        struct Curl_easy *data,
                                        void *user_data);

```

[↑ Back to docs](openssl_h_docs.md)


## V

### `valid`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)

### `verify`

```

CURLcode Curl_ossl_verifyhost(struct Curl_easy *data, struct connectdata *conn,
                              struct ssl_peer *peer, X509 *server_cer...
```

[↑ Back to docs](openssl_h_docs.md)

### `verifypeer`

```
 * Get the server cert, verify it and show it, etc., only call failf() if
 * ssl config verifypeer or -host is set. Otherwise all this is for
 * infor...
```

[↑ Back to docs](openssl_h_docs.md)

### `void`

```
#ifndef HAVE_KEYLOG_CALLBACK
  /* Set to true once a valid keylog entry has been created to avoid dupes.
     This is a bool and not a bitfield becaus...
```

[↑ Back to docs](openssl_h_docs.md)

### `vtls`

```
/*
 * This header should only be needed to get included by vtls.c, openssl.c
 * and ngtcp2.c
```

[↑ Back to docs](openssl_h_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openssl_h_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](openssl_h_docs.md)

### `Will`

```
 * Setup the OpenSSL X509_STORE in `ssl_ctx` for the cfilter `cf` and
 * easy handle `data`. Will allow reuse of a shared cache if suitable
 * and con...
```

[↑ Back to docs](openssl_h_docs.md)

### `was`

```
  BIT(x509_store_setup);            /* x509 store has been set up */
  BIT(reused_session);              /* session-ID was reused for this */
};
```

[↑ Back to docs](openssl_h_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](openssl_h_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](openssl_h_docs.md)


## X

### `X509`

```
  SSL*     ssl;
  X509*    server_cert;
  BIO_METHOD *bio_method;
```

[↑ Back to docs](openssl_h_docs.md)

### `X509_STORE`

```
/**
 * Setup the OpenSSL X509_STORE in `ssl_ctx` for the cfilter `cf` and
 * easy handle `data`. Will allow reuse of a shared cache if suitable
```

[↑ Back to docs](openssl_h_docs.md)

### `x509`

```
#endif
  BIT(x509_store_setup);            /* x509 store has been set up */
  BIT(reused_session);              /* session-ID was reused for this */
```

[↑ Back to docs](openssl_h_docs.md)

### `x509_store_setup`

```
#endif
  BIT(x509_store_setup);            /* x509 store has been set up */
  BIT(reused_session);              /* session-ID was reused for this */
```

[↑ Back to docs](openssl_h_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](openssl_h_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](openssl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
