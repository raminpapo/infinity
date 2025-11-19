# Keywords Index: vquic-tls.c

**Source:** `third_party/curl/lib/vquic/vquic-tls.c`
**Total Keywords:** 263

---


## A

### `ANY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ARRAYSIZE`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `abstract`

```
#elif defined(USE_GNUTLS)
#include <gnutls/abstract.h>
#include <gnutls/gnutls.h>
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `alpn`

```
                                   struct ssl_peer *peer,
                                   const char *alpn, size_t alpn_len,
                      ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `alpn_len`

```
                                   struct ssl_peer *peer,
                                   const char *alpn, size_t alpn_len,
                      ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `also`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `and`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `any`

```
    else {
      /* verifying the peer without any CA certificates will not work so
         use wolfssl's built-in default as fallback */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `application`

```

  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `are`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `available`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)


## B

### `backend`

```

  /* Open the file if a TLS or QUIC backend has not done this before. */
  Curl_tls_keylog_open();
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `basis`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `before`

```

  /* Open the file if a TLS or QUIC backend has not done this before. */
  Curl_tls_keylog_open();
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `built`

```
#else
    failf(data, "wolfSSL was built without keylog callback");
    result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](vquic-tls_c_docs.md)


## C

### `CAfile`

```
  if(conn_config->verifypeer) {
    const char * const ssl_cafile = conn_config->CAfile;
    const char * const ssl_capath = conn_config->CApath;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `CApath`

```
    const char * const ssl_cafile = conn_config->CAfile;
    const char * const ssl_capath = conn_config->CApath;

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `COPYING`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `CURLE_BAD_FUNCTION_ARGUMENT`

```
    failf(data, "wolfSSL failed to set ciphers: %s", error_buffer);
    result = CURLE_BAD_FUNCTION_ARGUMENT;
    goto out;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `CURLE_FAILED_INIT`

```
  struct ssl_primary_config *conn_config;
  CURLcode result = CURLE_FAILED_INIT;

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `CURLE_NOT_BUILT_IN`

```
    failf(data, "wolfSSL was built without keylog callback");
    result = CURLE_NOT_BUILT_IN;
    goto out;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `CURLE_OK`

```
  }
  result = CURLE_OK;

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `CURLE_OUT_OF_MEMORY`

```
  if(!ctx->wssl.ctx) {
    result = CURLE_OUT_OF_MEMORY;
    goto out;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `CURLE_PEER_FAILED_VERIFICATION`

```
            == WOLFSSL_FAILURE) {
        result = CURLE_PEER_FAILED_VERIFICATION;
      }
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `CURLE_SSL_CACERT_BADFILE`

```
              ssl_capath ? ssl_capath : "none");
        result = CURLE_SSL_CACERT_BADFILE;
        goto out;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `CURL_CA_FALLBACK`

```
    }
#ifdef CURL_CA_FALLBACK
    else {
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `CURLcode`

```

static CURLcode Curl_wssl_init_ctx(struct curl_tls_ctx *ctx,
                                   struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Copyright`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_cfilter`

```
static CURLcode Curl_wssl_init_ctx(struct curl_tls_ctx *ctx,
                                   struct Curl_cfilter *cf,
                             ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_easy`

```
                                   struct Curl_cfilter *cf,
                                   struct Curl_easy *data,
                               ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_gtls_client_trust_setup`

```
  if(!ctx->gtls.shared_creds->trust_setup) {
    CURLcode result = Curl_gtls_client_trust_setup(cf, data, &ctx->gtls);
    if(result)
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_gtls_ctx_init`

```
  (void)result;
  return Curl_gtls_ctx_init(&ctx->gtls, cf, data, peer,
                            (const unsigned char *)alpn, alpn_len,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_gtls_shared_creds_free`

```
    gnutls_deinit(ctx->gtls.session);
  Curl_gtls_shared_creds_free(&ctx->gtls.shared_creds);
#elif defined(USE_WOLFSSL)
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_gtls_verifyserver`

```
  if(conn_config->verifyhost) {
    result = Curl_gtls_verifyserver(data, ctx->gtls.session,
                                    conn_config, &data->s...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_oss_check_peer_cert`

```
  (void)conn_config;
  result = Curl_oss_check_peer_cert(cf, data, &ctx->ossl, peer);
#elif defined(USE_GNUTLS)
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_ossl_ctx_init`

```
  (void)result;
  return Curl_ossl_ctx_init(&ctx->ossl, cf, data, peer, TRNSPRT_QUIC,
                            (const unsigned char *)alpn, alpn_le...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_set_in_callback`

```
  if(data->set.ssl.fsslctx) {
    Curl_set_in_callback(data, true);
    result = (*data->set.ssl.fsslctx)(data, ctx->wssl.ctx,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_ssl_cf_get_primary_config`

```

  conn_config = Curl_ssl_cf_get_primary_config(cf);
  if(!conn_config) {
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_ssl_setup_x509_store`

```
  if(!ctx->ossl.x509_store_setup) {
    CURLcode result = Curl_ssl_setup_x509_store(cf, data, ctx->ossl.ssl_ctx);
    if(result)
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_tls_keylog_enabled`

```
  Curl_tls_keylog_open();
  if(Curl_tls_keylog_enabled()) {
#if defined(HAVE_SECRET_CALLBACK)
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_tls_keylog_open`

```
  /* Open the file if a TLS or QUIC backend has not done this before. */
  Curl_tls_keylog_open();
  if(Curl_tls_keylog_enabled()) {
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_tls_keylog_write_line`

```
  (void)ssl;
  Curl_tls_keylog_write_line(line);
}
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_vquic_tls_before_recv`

```

CURLcode Curl_vquic_tls_before_recv(struct curl_tls_ctx *ctx,
                                    struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_vquic_tls_cleanup`

```

void Curl_vquic_tls_cleanup(struct curl_tls_ctx *ctx)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_vquic_tls_ctx_setup`

```
                                   struct Curl_easy *data,
                                   Curl_vquic_tls_ctx_setup *cb_setup,
                    ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_vquic_tls_init`

```

CURLcode Curl_vquic_tls_init(struct curl_tls_ctx *ctx,
                             struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_vquic_tls_verify_peer`

```

CURLcode Curl_vquic_tls_verify_peer(struct curl_tls_ctx *ctx,
                                    struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_wssl_init_ctx`

```

static CURLcode Curl_wssl_init_ctx(struct curl_tls_ctx *ctx,
                                   struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_wssl_init_ssl`

```

static CURLcode Curl_wssl_init_ssl(struct curl_tls_ctx *ctx,
                                   struct Curl_easy *data,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Curl_wssl_setup_x509_store`

```
  if(!ctx->wssl.x509_store_setup) {
    CURLcode result = Curl_wssl_setup_x509_store(cf, data, &ctx->wssl);
    if(result)
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `callback`

```
#if defined(HAVE_SECRET_CALLBACK)
static void keylog_callback(const WOLFSSL *ssl, const char *line)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `callbacks`

```

/** SSL callbacks ***/

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `cb_setup`

```
                                   struct Curl_easy *data,
                                   Curl_vquic_tls_ctx_setup *cb_setup,
                    ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `cb_user_data`

```
                                   Curl_vquic_tls_ctx_setup *cb_setup,
                                   void *cb_user_data)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `cert`

```
    if(ssl_cafile || ssl_capath) {
      /* tell wolfSSL where to find CA certificates that are used to verify
         the server's certificate. */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `certificate`

```
    if(ssl_cafile || ssl_capath) {
      /* tell wolfSSL where to find CA certificates that are used to verify
         the server's certificate. */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `certificates`

```
    if(ssl_cafile || ssl_capath) {
      /* tell wolfSSL where to find CA certificates that are used to verify
         the server's certificate. */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `cfilters`

```
#include "curl_trc.h"
#include "cfilters.h"
#include "multiif.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `chance`

```

  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `char`

```
#if defined(HAVE_SECRET_CALLBACK)
static void keylog_callback(const WOLFSSL *ssl, const char *line)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `cipher_list13`

```

  if(wolfSSL_CTX_set_cipher_list(ctx->wssl.ctx, conn_config->cipher_list13 ?
                                 conn_config->cipher_list13 :
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ciphers`

```
    ERR_error_string_n(ERR_get_error(), error_buffer, sizeof(error_buffer));
    failf(data, "wolfSSL failed to set ciphers: %s", error_buffer);
    r...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `conn_config`

```
{
  struct ssl_primary_config *conn_config;
  CURLcode result = CURLE_FAILED_INIT;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `const`

```
#if defined(HAVE_SECRET_CALLBACK)
static void keylog_callback(const WOLFSSL *ssl, const char *line)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `copies`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `copy`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `copyright`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `crypto`

```
#include <gnutls/x509.h>
#include <gnutls/crypto.h>
#include <nettle/sha2.h>
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ctx`

```

static CURLcode Curl_wssl_init_ctx(struct curl_tls_ctx *ctx,
                                   struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `curl`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `curl_memory`

```
#include "curl_printf.h"
#include "curl_memory.h"
#include "memdebug.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `curl_printf`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `curl_setup`

```

#include "curl_setup.h"

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `curl_tls_ctx`

```

static CURLcode Curl_wssl_init_ctx(struct curl_tls_ctx *ctx,
                                   struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `curl_trc`

```
#include "urldata.h"
#include "curl_trc.h"
#include "cfilters.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `curves`

```

  if(wolfSSL_CTX_set1_groups_list(ctx->wssl.ctx, conn_config->curves ?
                                  conn_config->curves :
```

[↑ Back to docs](vquic-tls_c_docs.md)


## D

### `DEBUGASSERT`

```
  (void)data;
  DEBUGASSERT(!ctx->wssl.handle);
  DEBUGASSERT(ctx->wssl.ctx);
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `daniel`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `data`

```

#include "urldata.h"
#include "curl_trc.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `default`

```

  wolfSSL_CTX_set_default_verify_paths(ctx->wssl.ctx);

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `define`

```

#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `defined`

```

#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `described`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `distribute`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `distributed`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `distribution`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `docs`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `done`

```

  /* Open the file if a TLS or QUIC backend has not done this before. */
  Curl_tls_keylog_open();
```

[↑ Back to docs](vquic-tls_c_docs.md)


## E

### `ERR_error_string_n`

```
    char error_buffer[256];
    ERR_error_string_n(ERR_get_error(), error_buffer, sizeof(error_buffer));
    failf(data, "wolfSSL failed to set cipher...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ERR_get_error`

```
    char error_buffer[256];
    ERR_error_string_n(ERR_get_error(), error_buffer, sizeof(error_buffer));
    failf(data, "wolfSSL failed to set cipher...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `either`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `elif`

```
#include "vtls/openssl.h"
#elif defined(USE_GNUTLS)
#include <gnutls/abstract.h>
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `else`

```
    wolfSSL_CTX_set_keylog_callback(ctx->wssl.ctx, keylog_callback);
#else
    failf(data, "wolfSSL was built without keylog callback");
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `endif`

```
#include "vtls/wolfssl.h"
#endif

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `err`

```
#ifdef USE_OPENSSL
#include <openssl/err.h>
#include "vtls/openssl.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `error`

```
                                 QUIC_CIPHERS) != 1) {
    char error_buffer[256];
    ERR_error_string_n(ERR_get_error(), error_buffer, sizeof(error_...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `error_buffer`

```
                                 QUIC_CIPHERS) != 1) {
    char error_buffer[256];
    ERR_error_string_n(ERR_get_error(), error_buffer, sizeof(error_...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `express`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)


## F

### `Fail`

```
      if(SSL_SUCCESS != rc) {
        /* Fail if we insist on successfully verifying the server. */
        failf(data, "error setting certificate ver...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `failed`

```
    ERR_error_string_n(ERR_get_error(), error_buffer, sizeof(error_buffer));
    failf(data, "wolfSSL failed to set ciphers: %s", error_buffer);
    r...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `failf`

```
    ERR_error_string_n(ERR_get_error(), error_buffer, sizeof(error_buffer));
    failf(data, "wolfSSL failed to set ciphers: %s", error_buffer);
    r...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `fallback`

```
      /* verifying the peer without any CA certificates will not work so
         use wolfssl's built-in default as fallback */
      wolfSSL_CTX_set_...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `false`

```
                                      data->set.ssl.fsslctxp);
    Curl_set_in_callback(data, false);
    if(result) {
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `file`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `files`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `find`

```
    if(ssl_cafile || ssl_capath) {
      /* tell wolfSSL where to find CA certificates that are used to verify
         the server's certificate. */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `fsslctx`

```
  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
    Curl_set_in_callback(data, true);
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `fsslctxp`

```
    result = (*data->set.ssl.fsslctx)(data, ctx->wssl.ctx,
                                      data->set.ssl.fsslctxp);
    Curl_set_in_callback(dat...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `furnished`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)


## G

### `give`

```

  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `gnutls`

```
#elif defined(USE_GNUTLS)
#include <gnutls/abstract.h>
#include <gnutls/gnutls.h>
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `gnutls_deinit`

```
  if(ctx->gtls.session)
    gnutls_deinit(ctx->gtls.session);
  Curl_gtls_shared_creds_free(&ctx->gtls.shared_creds);
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `goto`

```
    result = CURLE_FAILED_INIT;
    goto out;
  }
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `gtls`

```
#include <nettle/sha2.h>
#include "vtls/gtls.h"
#elif defined(USE_WOLFSSL)
```

[↑ Back to docs](vquic-tls_c_docs.md)


## H

### `HAVE_SECRET_CALLBACK`

```

#if defined(HAVE_SECRET_CALLBACK)
static void keylog_callback(const WOLFSSL *ssl, const char *line)
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `handle`

```
  (void)data;
  DEBUGASSERT(!ctx->wssl.handle);
  DEBUGASSERT(ctx->wssl.ctx);
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `happen`

```
#else
#error "no TLS lib in used, should not happen"
  return CURLE_FAILED_INIT;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `has`

```

  /* Open the file if a TLS or QUIC backend has not done this before. */
  Curl_tls_keylog_open();
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `have`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `haxx`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `html`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `https`

```
 * you should have received as part of this distribution. The terms
 * are also available at https://curl.se/docs/copyright.html.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)


## I

### `Identifier`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ifdef`

```

#ifdef USE_OPENSSL
#include <openssl/err.h>
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ifndef`

```

#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `implied`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `include`

```

#include "curl_setup.h"

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `infof`

```
      }
      infof(data, " CAfile: %s", ssl_cafile ? ssl_cafile : "none");
      infof(data, " CApath: %s", ssl_capath ? ssl_capath : "none");
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `insist`

```
      if(SSL_SUCCESS != rc) {
        /* Fail if we insist on successfully verifying the server. */
        failf(data, "error setting certificate ver...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `int`

```
/* The last 3 #include files should be in this order */
#include "curl_printf.h"
#include "curl_memory.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `interfere`

```

  /* give application a chance to interfere with SSL set up. */
  if(data->set.ssl.fsslctx) {
```

[↑ Back to docs](vquic-tls_c_docs.md)


## K

### `KIND`

```
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `keylog`

```
#include "multiif.h"
#include "vtls/keylog.h"
#include "vtls/vtls.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `keylog_callback`

```
#if defined(HAVE_SECRET_CALLBACK)
static void keylog_callback(const WOLFSSL *ssl, const char *line)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)


## L

### `License`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `last`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `lib`

```
#else
#error "no TLS lib in used, should not happen"
  return CURLE_FAILED_INIT;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `licensed`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `line`

```
#if defined(HAVE_SECRET_CALLBACK)
static void keylog_callback(const WOLFSSL *ssl, const char *line)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `locations`

```
      int rc =
        wolfSSL_CTX_load_verify_locations_ex(ctx->wssl.ctx, ssl_cafile,
                                             ssl_capath,
```

[↑ Back to docs](vquic-tls_c_docs.md)


## M

### `may`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `memdebug`

```
#include "curl_memory.h"
#include "memdebug.h"

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `memset`

```
#endif
  memset(ctx, 0, sizeof(*ctx));
}
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `merge`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `modify`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `multiif`

```
#include "cfilters.h"
#include "multiif.h"
#include "vtls/keylog.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)


## N

### `NULL`

```

    wolfSSL_CTX_set_verify(ctx->wssl.ctx, SSL_VERIFY_PEER, NULL);
    if(ssl_cafile || ssl_capath) {
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `nettle`

```
#include <gnutls/crypto.h>
#include <nettle/sha2.h>
#include "vtls/gtls.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `none`

```
              "  CAfile: %s CApath: %s",
              ssl_cafile ? ssl_cafile : "none",
              ssl_capath ? ssl_capath : "none");
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `not`

```

  /* Open the file if a TLS or QUIC backend has not done this before. */
  Curl_tls_keylog_open();
```

[↑ Back to docs](vquic-tls_c_docs.md)


## O

### `Open`

```

  /* Open the file if a TLS or QUIC backend has not done this before. */
  Curl_tls_keylog_open();
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `openssl`

```
#ifdef USE_OPENSSL
#include <openssl/err.h>
#include "vtls/openssl.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `opt`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `options`

```
#elif defined(USE_WOLFSSL)
#include <wolfssl/options.h>
#include <wolfssl/ssl.h>
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `order`

```

/* The last 3 #include files should be in this order */
#include "curl_printf.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ossl`

```
  (void)result;
  return Curl_ossl_ctx_init(&ctx->ossl, cf, data, peer, TRNSPRT_QUIC,
                            (const unsigned char *)alpn, alpn_le...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `out`

```
    result = CURLE_FAILED_INIT;
    goto out;
  }
```

[↑ Back to docs](vquic-tls_c_docs.md)


## P

### `POLY1305_SHA256`

```
  "TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_"               \
  "POLY1305_SHA256:TLS_AES_128_CCM_SHA256"
#define QUIC_GROUPS "P-256:...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Project`

```
 *                                  _   _ ____  _
 *  Project                     ___| | | |  _ \| |
 *                             / __| | | | |_) | ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `part`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `peer`

```

  if(conn_config->verifypeer) {
    const char * const ssl_cafile = conn_config->CAfile;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `permit`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `persons`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `publish`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_c_docs.md)


## Q

### `QUIC`

```

#define QUIC_CIPHERS                                                          \
  "TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_"      ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `QUIC_CIPHERS`

```

#define QUIC_CIPHERS                                                          \
  "TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_"      ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `QUIC_GROUPS`

```
  "POLY1305_SHA256:TLS_AES_128_CCM_SHA256"
#define QUIC_GROUPS "P-256:P-384:P-521"

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `quic`

```
#include <wolfssl/ssl.h>
#include <wolfssl/quic.h>
#include "vtls/wolfssl.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)


## R

### `received`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `result`

```
  struct ssl_primary_config *conn_config;
  CURLcode result = CURLE_FAILED_INIT;

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `return`

```
  }
  return result;
}
```

[↑ Back to docs](vquic-tls_c_docs.md)


## S

### `SPDX`

```
 *
 * SPDX-License-Identifier: curl
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `SSL`

```
#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `SSL_CTX_free`

```
  if(result && ctx->wssl.ctx) {
    SSL_CTX_free(ctx->wssl.ctx);
    ctx->wssl.ctx = NULL;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `SSL_SUCCESS`

```
                                             WOLFSSL_LOAD_FLAG_IGNORE_ERR);
      if(SSL_SUCCESS != rc) {
        /* Fail if we insist on successfully...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `SSL_VERIFY_NONE`

```
  else {
    wolfSSL_CTX_set_verify(ctx->wssl.ctx, SSL_VERIFY_NONE, NULL);
  }
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `SSL_VERIFY_PEER`

```

    wolfSSL_CTX_set_verify(ctx->wssl.ctx, SSL_VERIFY_PEER, NULL);
    if(ssl_cafile || ssl_capath) {
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `SSL_free`

```
  if(ctx->ossl.ssl)
    SSL_free(ctx->ossl.ssl);
  if(ctx->ossl.ssl_ctx)
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `STRING_SSL_PINNEDPUBLICKEY`

```
                                    conn_config, &data->set.ssl, peer,
                                    data->set.str[STRING_SSL_PINNEDPUBLICKEY]);...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Software`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `Stenberg`

```
 *
 * Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `sell`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `server`

```
      /* tell wolfSSL where to find CA certificates that are used to verify
         the server's certificate. */
      int rc =
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `session`

```
#elif defined(USE_GNUTLS)
  if(ctx->gtls.session)
    gnutls_deinit(ctx->gtls.session);
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `set`

```

#include "curl_setup.h"

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `setting`

```
        /* Fail if we insist on successfully verifying the server. */
        failf(data, "error setting certificate verify locations:"
              ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `sha2`

```
#include <gnutls/crypto.h>
#include <nettle/sha2.h>
#include "vtls/gtls.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `shared_creds`

```
    gnutls_deinit(ctx->gtls.session);
  Curl_gtls_shared_creds_free(&ctx->gtls.shared_creds);
#elif defined(USE_WOLFSSL)
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `short`

```
    wolfSSL_UseSNI(ctx->wssl.handle, WOLFSSL_SNI_HOST_NAME,
                   peer->sni, (unsigned short)strlen(peer->sni));
  }
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `should`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `signaled`

```
    if(result) {
      failf(data, "error signaled by ssl ctx callback");
      goto out;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `size_t`

```
                                   struct ssl_peer *peer,
                                   const char *alpn, size_t alpn_len,
                      ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `sizeof`

```
#ifndef ARRAYSIZE
#define ARRAYSIZE(A) (sizeof(A)/sizeof((A)[0]))
#endif
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `sni`

```

  if(peer->sni) {
    wolfSSL_UseSNI(ctx->wssl.handle, WOLFSSL_SNI_HOST_NAME,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `software`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ssl`

```
#ifdef USE_OPENSSL
#include <openssl/err.h>
#include "vtls/openssl.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ssl_cafile`

```
  if(conn_config->verifypeer) {
    const char * const ssl_cafile = conn_config->CAfile;
    const char * const ssl_capath = conn_config->CApath;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ssl_capath`

```
    const char * const ssl_cafile = conn_config->CAfile;
    const char * const ssl_capath = conn_config->CApath;

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ssl_ctx`

```
  (void)result;
  return Curl_ossl_ctx_init(&ctx->ossl, cf, data, peer, TRNSPRT_QUIC,
                            (const unsigned char *)alpn, alpn_le...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ssl_peer`

```
                                   struct Curl_easy *data,
                                   struct ssl_peer *peer,
                                 ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ssl_primary_config`

```
{
  struct ssl_primary_config *conn_config;
  CURLcode result = CURLE_FAILED_INIT;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `ssl_user_data`

```
                             Curl_vquic_tls_ctx_setup *cb_setup,
                             void *cb_user_data, void *ssl_user_data)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `static`

```
#if defined(HAVE_SECRET_CALLBACK)
static void keylog_callback(const WOLFSSL *ssl, const char *line)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `str`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `strlen`

```
    wolfSSL_UseSNI(ctx->wssl.handle, WOLFSSL_SNI_HOST_NAME,
                   peer->sni, (unsigned short)strlen(peer->sni));
  }
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `struct`

```

static CURLcode Curl_wssl_init_ctx(struct curl_tls_ctx *ctx,
                                   struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `successfully`

```
      if(SSL_SUCCESS != rc) {
        /* Fail if we insist on successfully verifying the server. */
        failf(data, "error setting certificate ver...
```

[↑ Back to docs](vquic-tls_c_docs.md)


## T

### `TLS`

```
#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `TLS_AES_128_CCM_SHA256`

```
  "TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_"               \
  "POLY1305_SHA256:TLS_AES_128_CCM_SHA256"
#define QUIC_GROUPS "P-256:...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `TLS_AES_128_GCM_SHA256`

```
#define QUIC_CIPHERS                                                          \
  "TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_"       ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `TLS_AES_256_GCM_SHA384`

```
#define QUIC_CIPHERS                                                          \
  "TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_"       ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `TLS_CHACHA20_`

```
#define QUIC_CIPHERS                                                          \
  "TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_"       ...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `TRNSPRT_QUIC`

```
  (void)result;
  return Curl_ossl_ctx_init(&ctx->ossl, cf, data, peer, TRNSPRT_QUIC,
                            (const unsigned char *)alpn, alpn_le...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `TRUE`

```
      return result;
    ctx->ossl.x509_store_setup = TRUE;
  }
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `The`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `This`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `tell`

```
    if(ssl_cafile || ssl_capath) {
      /* tell wolfSSL where to find CA certificates that are used to verify
         the server's certificate. */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `terms`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `that`

```
    if(ssl_cafile || ssl_capath) {
      /* tell wolfSSL where to find CA certificates that are used to verify
         the server's certificate. */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `the`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `this`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `tls`

```
#include <openssl/err.h>
#include "vtls/openssl.h"
#elif defined(USE_GNUTLS)
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `true`

```
  if(data->set.ssl.fsslctx) {
    Curl_set_in_callback(data, true);
    result = (*data->set.ssl.fsslctx)(data, ctx->wssl.ctx,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `trust_setup`

```
#elif defined(USE_GNUTLS)
  if(!ctx->gtls.shared_creds->trust_setup) {
    CURLcode result = Curl_gtls_client_trust_setup(cf, data, &ctx->gtls);
```

[↑ Back to docs](vquic-tls_c_docs.md)


## U

### `USE_GNUTLS`

```
#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `USE_HTTP3`

```

#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `USE_OPENSSL`

```
#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `USE_WOLFSSL`

```
#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `under`

```
 * copies of the Software, and permit persons to whom the Software is
 * furnished to do so, under the terms of the COPYING file.
 *
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `unsigned`

```
  if(alpn)
    wolfSSL_set_alpn_protos(ctx->wssl.handle, (const unsigned char *)alpn,
                            (unsigned int)alpn_len);
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `urldata`

```

#include "urldata.h"
#include "curl_trc.h"
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `use`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `used`

```
    if(ssl_cafile || ssl_capath) {
      /* tell wolfSSL where to find CA certificates that are used to verify
         the server's certificate. */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `user_data`

```
                                   Curl_vquic_tls_ctx_setup *cb_setup,
                                   void *cb_user_data)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)


## V

### `verify`

```

  wolfSSL_CTX_set_default_verify_paths(ctx->wssl.ctx);

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `verifyhost`

```
#elif defined(USE_GNUTLS)
  if(conn_config->verifyhost) {
    result = Curl_gtls_verifyserver(data, ctx->gtls.session,
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `verifying`

```
      if(SSL_SUCCESS != rc) {
        /* Fail if we insist on successfully verifying the server. */
        failf(data, "error setting certificate ver...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `verifypeer`

```

  if(conn_config->verifypeer) {
    const char * const ssl_cafile = conn_config->CAfile;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `void`

```
#if defined(HAVE_SECRET_CALLBACK)
static void keylog_callback(const WOLFSSL *ssl, const char *line)
{
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `vquic`

```
#include "vtls/vtls.h"
#include "vquic-tls.h"

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `vtls`

```
#include <openssl/err.h>
#include "vtls/openssl.h"
#elif defined(USE_GNUTLS)
```

[↑ Back to docs](vquic-tls_c_docs.md)


## W

### `WARRANTY`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `WITHOUT`

```
 *
 * This software is distributed on an "AS IS" basis, WITHOUT WARRANTY OF ANY
 * KIND, either express or implied.
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `WOLFSSL`

```
#if defined(USE_HTTP3) && \
  (defined(USE_OPENSSL) || defined(USE_GNUTLS) || defined(USE_WOLFSSL))

```

[↑ Back to docs](vquic-tls_c_docs.md)

### `WOLFSSL_FAILURE`

```
      if(wolfSSL_X509_check_host(cert, peer->sni, strlen(peer->sni), 0, NULL)
            == WOLFSSL_FAILURE) {
        result = CURLE_PEER_FAILED_VER...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `WOLFSSL_LOAD_FLAG_IGNORE_ERR`

```
                                             ssl_capath,
                                             WOLFSSL_LOAD_FLAG_IGNORE_ERR);
      if(SSL_SUCC...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `WOLFSSL_SNI_HOST_NAME`

```
  if(peer->sni) {
    wolfSSL_UseSNI(ctx->wssl.handle, WOLFSSL_SNI_HOST_NAME,
                   peer->sni, (unsigned short)strlen(peer->sni));
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `WOLFSSL_X509`

```
    if(peer->sni) {
      WOLFSSL_X509* cert = wolfSSL_get_peer_certificate(ctx->wssl.handle);
      if(wolfSSL_X509_check_host(cert, peer->sni, strle...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `was`

```
#else
    failf(data, "wolfSSL was built without keylog callback");
    result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `where`

```
    if(ssl_cafile || ssl_capath) {
      /* tell wolfSSL where to find CA certificates that are used to verify
         the server's certificate. */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `which`

```
 *
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `whom`

```
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
 * f...
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `will`

```
    else {
      /* verifying the peer without any CA certificates will not work so
         use wolfssl's built-in default as fallback */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `with`

```
#else
    failf(data, "wolfSSL was built without keylog callback");
    result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `without`

```
#else
    failf(data, "wolfSSL was built without keylog callback");
    result = CURLE_NOT_BUILT_IN;
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `wolfssl`

```
#elif defined(USE_WOLFSSL)
#include <wolfssl/options.h>
#include <wolfssl/ssl.h>
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `work`

```
    else {
      /* verifying the peer without any CA certificates will not work so
         use wolfssl's built-in default as fallback */
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `wssl`

```

static CURLcode Curl_wssl_init_ctx(struct curl_tls_ctx *ctx,
                                   struct Curl_cfilter *cf,
```

[↑ Back to docs](vquic-tls_c_docs.md)


## X

### `x509`

```
#include <gnutls/gnutls.h>
#include <gnutls/x509.h>
#include <gnutls/crypto.h>
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `x509_store_setup`

```
#ifdef USE_OPENSSL
  if(!ctx->ossl.x509_store_setup) {
    CURLcode result = Curl_ssl_setup_x509_store(cf, data, ctx->ossl.ssl_ctx);
```

[↑ Back to docs](vquic-tls_c_docs.md)


## Y

### `You`

```
 *
 * You may opt to use, copy, modify, merge, publish, distribute and/or sell
 * copies of the Software, and permit persons to whom the Software is
```

[↑ Back to docs](vquic-tls_c_docs.md)

### `you`

```
 * This software is licensed as described in the file COPYING, which
 * you should have received as part of this distribution. The terms
 * are also a...
```

[↑ Back to docs](vquic-tls_c_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
